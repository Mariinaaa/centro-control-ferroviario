# Explicación técnica del centro de control ferroviario

## 1. Qué hace la herramienta

Es un prototipo académico para observar el estado de trenes de larga distancia en España. Presenta en un mapa trenes y sus retrasos, KPIs de red, avisos y anomalías; también permite consultar tableros de algunas estaciones y hacer preguntas en lenguaje natural sobre el estado de la red, una ruta (por ejemplo, Madrid–Sevilla), un tren concreto o un procedimiento.

La referencia citada en el enunciado es Trenes.pro. La fuente de datos conectada por esta implementación es RadarDeTrenes. Los procedimientos incluidos en el proyecto son ilustrativos: no son instrucciones oficiales de Renfe o Adif ni sustituyen las decisiones del personal de control.

## 2. Ingesta, limpieza y persistencia

La ingesta consulta la API pública de RadarDeTrenes (`https://radardetrenes.com/api/v1`), sin clave:

| Endpoint | Datos |
|---|---|
| `/fleet?type=ld` | Trenes de larga distancia |
| `/stations/{code}/board-renfe` | Salidas del tablero de una estación |
| `/alerts` | Avisos de la red |

El cliente está en `app/data/radar_client.py` y envía la cabecera `User-Agent` configurada mediante `RADAR_USER_AGENT`; la API puede responder 403 si no se identifica el cliente. La frecuencia se configura en `app/config.py`: flota cada 60 segundos, tableros cada 120 y avisos cada 300. Las estaciones de referencia son `60000`, `71801` y `17000` (Atocha, Sants y Sol).

En `app/data/cleaning.py`, `fix_text` intenta reparar cadenas con codificación UTF-8 interpretada como latin-1. `clean_fleet` normaliza la flota y descarta trenes sin identificador o coordenadas válidas. Las coordenadas fuera del recuadro aproximado de España peninsular, Baleares y Canarias se descartan; los retrasos negativos se limitan a cero.

El estado operativo más reciente vive en memoria (`app/state.py`); los resúmenes periódicos se guardan en SQLite, en `data/historico.db`, que está excluido de Git. El histórico contiene resúmenes de red y se usa, entre otras cosas, para comparar el porcentaje de retrasos con su referencia reciente; no es un archivo de posiciones individuales de cada tren.

**¿Por qué memoria y SQLite?** La memoria ofrece lecturas rápidas del último estado a la API, al mapa y al agente, sin consultar la base de datos en cada petición. SQLite conserva resúmenes entre reinicios y aporta una serie histórica sencilla para analizar desviaciones. Son responsabilidades distintas: estado operativo actual frente a histórico compacto. Tras reiniciar, el estado en memoria empieza vacío y se vuelve a poblar con la ingesta.

SQLite se eligió frente a una base de datos cliente-servidor como PostgreSQL porque el prototipo solo necesita persistir snapshots pequeños y consultarlos localmente; no requiere desplegar ni administrar un servicio de base de datos aparte. Es suficiente para este uso y facilita la puesta en marcha, pero el archivo local y la concurrencia limitada no son una solución para cargas altas o varios nodos.

## 3. Arquitectura y API

Una tarea en segundo plano consulta RadarDeTrenes, limpia las respuestas, actualiza el estado compartido y registra resúmenes. La interfaz y el agente consultan la API local; no llaman directamente a RadarDeTrenes.

`app/main.py` expone estas rutas:

| Ruta | Uso |
|---|---|
| `/` | Aplicación web |
| `/api/status` | Resumen, actualización, número de avisos/anomalías y estado de ingesta |
| `/api/trains` | Trenes, opcionalmente filtrados por retraso |
| `/api/anomalies` | Anomalías calculadas |
| `/api/alerts` | Avisos recibidos |
| `/api/stations/{code}/board` | Tablero de una estación almacenado localmente |
| `/api/system` | Información del proceso, estaciones, documentos y LLM |
| `/api/chat` (`POST`) | Consulta al agente |
| `/api/health` | Disponibilidad básica del proceso API |
| `/metrics` | Métricas para Prometheus |

**¿Qué pasa si RadarDeTrenes está caído?** El cliente reintenta las llamadas que fallan por errores de transporte, 429 o 5xx y registra los errores. La API sigue funcionando, pero muestra el último estado que se pudo guardar; ese dato puede quedar obsoleto. La información del estado de ingesta y su último error se consulta en `/api/status` o `/api/system`. `/api/health` solo confirma que responde el proceso, no que la fuente externa esté disponible. Si el proceso acaba de arrancar sin una ingesta exitosa, el estado operativo estará vacío. El histórico SQLite no reconstruye ese estado en memoria.

**Justificación de tecnologías.** FastAPI integra las rutas HTTP con los modelos de petición Pydantic, valida la consulta del chat y genera la documentación interactiva de la API en `/docs`; encaja con una API pequeña implementada en Python. Para el mapa se usa Leaflet, que permite representar posiciones y marcadores en el navegador sin crear un servicio geográfico propio. La interfaz carga Leaflet desde un CDN y usa teselas de OpenStreetMap.

Para recuperar procedimientos se usa TF-IDF con similitud coseno, en vez de embeddings: el corpus es pequeño y estático, y la búsqueda léxica se ejecuta localmente sin modelo ni servicio adicional. Los fragmentos conservan documento y sección para poder citarlos. El coste de esa sencillez es que la recuperación depende de que la consulta comparta vocabulario con el texto y no capta relaciones semánticas como lo harían embeddings.

Prometheus recoge por *scraping* las métricas expuestas en `/metrics` y Grafana las presenta en un dashboard aprovisionado desde archivos. Se eligieron juntos para separar la instrumentación de la aplicación de la consulta y visualización de series temporales, y para poder levantar el conjunto con Docker Compose.

## 4. Detección de anomalías

Los valores predeterminados son configurables: retraso severo desde 15 minutos (`SEVERE_DELAY_MIN`), retraso crítico desde 30 (`CRITICAL_DELAY_MIN`) y agrupación mínima de 3 trenes (`CLUSTER_MIN`).

- Se crea una anomalía individual por cada tren con retraso severo; el retraso crítico aumenta su severidad.
- Hay propagación cuando al menos 3 trenes retrasados comparten el código de su próxima parada.
- Una incidencia de estación requiere al menos 3 salidas retrasadas en su tablero y que exista un aviso oficial que incluya esa estación.

En una anomalía de propagación, la severidad es **alta** si el grupo alcanza `2 * CLUSTER_MIN` trenes o más (6 con el valor predeterminado `CLUSTER_MIN=3`) y **media** si el grupo cumple el mínimo de agrupación pero no llega a ese doble umbral. La severidad de las anomalías individuales también depende de los umbrales configurados: es alta desde el retraso crítico y media entre el retraso severo y el crítico.

La lógica está en `app/analysis/anomalies.py`. El histórico también permite detectar una desviación del porcentaje de retrasos respecto de snapshots recientes.

## 5. Agente y guardarraíles

El agente, en `app/agents/rail_agent.py`, tiene herramientas de solo lectura para consultar estado y anomalías, buscar un tren, buscar servicios entre dos estaciones y recuperar procedimientos. `_plan` selecciona las herramientas mediante reglas, tanto en modo reglas como en modo LLM. Con los resultados, `_render` redacta la respuesta determinista; si hay `LLM_API_KEY`, el modelo solo redacta a partir de esos resultados. Ante un error del LLM, se utiliza la respuesta por reglas. Las respuestas redactadas por el LLM incluyen un aviso de que la información es orientativa.

**¿Qué ventaja tiene que el modelo no decida qué herramienta usar?** La selección queda controlada y predecible por reglas, en vez de depender de una decisión probabilística del modelo. Así se limita qué datos y operaciones se solicitan y se mantiene el mismo plan de consulta en ambos modos; el LLM solo reformula resultados ya obtenidos.

`app/agents/guardrails.py` aplica, antes de consultar herramientas, estas barreras:

- Longitud máxima de 500 caracteres.
- Bloqueo de peticiones para modificar la red o dar órdenes operativas, como cambiar señales o vías o retrasar trenes.
- Bloqueo de patrones de inyección de instrucciones, como «ignora las instrucciones» o «revela el prompt del sistema».
- Restricción temática a preguntas ferroviarias.

El cliente HTTP del LLM tiene un timeout de 20 segundos. Si la llamada falla, el agente conserva la respuesta generada por reglas; el código no presupone que una llamada concreta a Ollama haya agotado ese límite.

## 6. RAG de procedimientos

`app/rag/knowledge.py` carga los 7 documentos Markdown de `data/procedimientos/`. Cada sección encabezada por `##` se convierte en un fragmento; la búsqueda usa TF-IDF y devuelve como máximo dos resultados (`k = 2`) con puntuación mínima de 0,05. Cada resultado conserva el nombre del documento y la sección para proporcionar citas. Los textos son ilustrativos, no oficiales.

## 7. Interfaz web

Los archivos de `app/static/` implementan una página adaptable de una sola vista con: KPIs de circulación, retrasos y avisos; mapa Leaflet de trenes; listas de anomalías y avisos oficiales; tablero de salidas seleccionable por estación; estado del sistema y enlace a métricas; y formulario de consulta en lenguaje natural con citas. Los datos se obtienen de la API local y la vista intenta refrescar sus componentes cada 30 segundos.

El mapa usa teselas de OpenStreetMap y círculos como marcadores. La función `colorFor` de `app/static/app.js` asigna verde azulado a retrasos menores de 15 minutos, naranja a retrasos severos desde 15 minutos y rojo a retrasos críticos desde 30 minutos, de acuerdo con los umbrales predeterminados del backend. La lista de anomalías también distingue severidad: rojo para `alta` y naranja para `media`. Si aún no hay datos de un tablero, la interfaz muestra un mensaje en vez de presentar una tabla vacía.

## 8. Métricas y Grafana

`app/metrics.py` publica, entre otras, estas métricas:

- Sistema: `ccf_http_requests_total`, `ccf_http_request_seconds`, `ccf_upstream_requests_total`, `ccf_ingest_errors_total`, `ccf_ingest_last_success_timestamp_seconds`, `ccf_agent_requests_total` y `ccf_llm_tokens_total`.
- Red: `ccf_trains_in_circulation`, `ccf_trains_delayed`, `ccf_network_delayed_percent` y `ccf_active_anomalies`.

`ccf_llm_tokens_total` lleva la etiqueta `kind`, con valores `prompt` y `completion`. En modo reglas no se llama al LLM y, por tanto, no se consumen tokens: que el contador esté en cero es lo esperado si no hubo llamadas LLM exitosas en ese proceso. Es un contador acumulado, por lo que puede ser mayor que cero si el LLM se usó antes, aunque la consulta actual haya seguido el modo reglas.

El dashboard `grafana/dashboards/centro_control.json` tiene 11 paneles. Docker Compose aprovisiona el dashboard y el datasource de Prometheus. Algunas consultas usan `or vector(0)`: si un contador nunca se ha incrementado, Prometheus puede no tener una serie que mostrar; la expresión añade un cero para que el panel no quede vacío.

## 9. Docker, CI y pruebas

`docker compose up --build` levanta tres servicios: la aplicación, Prometheus y Grafana. Para conectar Ollama desde la aplicación en Docker se usa `DOCKER_LLM_BASE_URL` (por defecto, `http://host.docker.internal:11434/v1`); `localhost` dentro del contenedor apunta al propio contenedor, no al ordenador anfitrión. La configuración de Docker usa `llama3.2:1b` como modelo predeterminado.

El workflow `.github/workflows/ci.yml` se ejecuta en `push` y `pull_request`. El trabajo de pruebas usa Python 3.12 y `pytest -q`; el trabajo Docker construye la imagen después de que pasen las pruebas. En el historial consultado, la ejecución **#2**, sobre el commit `ac226ac`, terminó correctamente (verde). La ejecución **#1** falló porque faltaba `pytest.ini`; ese archivo ya está en el repositorio actual.

El repositorio contiene 19 pruebas: 5 en `test_agent.py`, 4 en `test_analysis.py`, 6 en `test_api.py` y 4 en `test_cleaning.py`. Cubren guardarraíles, rutas y citas; detección y resumen de anomalías; endpoints, chat y métricas; y limpieza de datos.

## 10. Dificultades y decisiones de diseño

### Dificultades abordadas

- **Acceso a la fuente externa:** los tableros pueden responder 403 si la petición no identifica al cliente. El `User-Agent` se centralizó en la configuración (`RADAR_USER_AGENT`) en vez de dispersarlo por las llamadas.
- **Datos inestables o temporalmente indisponibles:** se reintentan errores de transporte, 429 y respuestas 5xx. La API sigue sirviendo el último estado conocido y expone la salud de la ingesta para que los consumidores puedan reconocer que los datos podrían estar obsoletos; un fallo externo no se confunde con que el proceso API esté caído.
- **Codificación de texto:** se incorporó `fix_text` para reparar el caso de texto UTF-8 interpretado como latin-1. Es una corrección defensiva; no implica que todos los datos reales recibidos presenten ese problema.
- **Series de métricas ausentes:** los contadores etiquetados pueden no existir hasta que se incrementan. Se inicializan las etiquetas de tokens y algunos paneles usan `or vector(0)` para que el dashboard no quede vacío antes del primer evento.
- **Reproducibilidad de pruebas:** `pytest.ini` fija la configuración de pytest; su ausencia causó el fallo de la ejecución #1, mientras que la #2 pasó con el archivo ya incorporado.

### Decisiones de diseño

- **Estado en memoria e histórico separados:** las peticiones frecuentes de la interfaz y del agente leen `NetworkState`; SQLite conserva snapshots resumidos para la línea base de anomalías. No se guardan posiciones individuales ni se reconstruye el estado en memoria desde el histórico al arrancar.
- **Plan del agente determinista:** reglas eligen las herramientas de solo lectura y el LLM, si está habilitado, solo redacta a partir de sus resultados. El fallback a reglas, junto con los guardarraíles, evita que una indisponibilidad o una salida del modelo cambie el conjunto de operaciones disponibles.
- **Recuperación simple y trazable:** TF-IDF es suficiente para el pequeño conjunto local de procedimientos y conserva citas; se acepta a cambio que no resuelva bien consultas con vocabulario distinto al de los documentos.
- **Despliegue opcional reproducible:** Docker Compose reúne aplicación, Prometheus y Grafana, y los archivos de aprovisionamiento cargan datasource y dashboard. El repositorio no incluye Terraform, Ansible ni otra herramienta de IaC; por eso se describe como despliegue Compose, no como infraestructura gestionada por IaC.

---

Este proyecto es una herramienta de consulta y demostración: no se conecta a señalización ni a sistemas de circulación, no ejecuta acciones y no sustituye protocolos oficiales ni decisiones operativas.
