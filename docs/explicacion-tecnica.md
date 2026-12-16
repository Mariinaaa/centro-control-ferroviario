# Explicación técnica del centro de control ferroviario

## 1. Qué hace la herramienta

Es un prototipo académico para observar el estado de trenes de larga distancia en España. Presenta en un mapa trenes y sus retrasos, KPIs de red, avisos y anomalías; también permite consultar tableros de algunas estaciones y hacer preguntas en lenguaje natural sobre el estado de la red, una ruta (por ejemplo, Madrid–Sevilla), un tren concreto o un procedimiento.

La implementación obtiene los datos de RadarDeTrenes. El PDF del enunciado no está incluido en el repositorio, así que aquí no se puede comprobar si cita Trenes.pro como referencia. Los procedimientos incluidos en el proyecto son ilustrativos: no son instrucciones oficiales de Renfe o Adif ni sustituyen las decisiones del personal de control.

## 2. Ingesta, limpieza y persistencia

La ingesta consulta la API pública de RadarDeTrenes (`https://radardetrenes.com/api/v1`), sin clave:

| Endpoint | Datos |
|---|---|
| `/fleet?type=ld` | Trenes de larga distancia |
| `/stations/{code}/board-renfe` | Salidas del tablero de una estación |
| `/alerts` | Avisos de la red |

El cliente está en `app/data/radar_client.py` y envía la cabecera `User-Agent` configurada mediante `RADAR_USER_AGENT`; la API puede responder 403 si no se identifica el cliente. La frecuencia se configura en `app/config.py`: flota cada 60 segundos, tableros cada 120 y avisos cada 300. Las estaciones de referencia se identifican con los códigos `60000`, `71801` y `17000`. No incluyo sus nombres porque no he podido contrastar esa correspondencia con la documentación de RadarDeTrenes.

En `app/data/cleaning.py`, `fix_text` intenta reparar cadenas con codificación UTF-8 interpretada como latin-1. `clean_fleet` normaliza la flota y descarta trenes sin identificador o sin coordenadas numéricas dentro del intervalo de latitud 27–44,5 y longitud −19–5. Es un rectángulo aproximado que incluye la península, Baleares y Canarias, pero también zonas fuera de España; no comprueba fronteras. Los retrasos negativos se limitan a cero.

El estado operativo más reciente vive en memoria (`app/state.py`); los resúmenes periódicos se guardan en SQLite, en `data/historico.db`, que está excluido de Git. El histórico contiene resúmenes de red y se usa, entre otras cosas, para comparar el porcentaje de retrasos con su referencia reciente; no es un archivo de posiciones individuales de cada tren.

La API y el agente leen el estado actual de la memoria, mientras que SQLite guarda los resúmenes para poder consultarlos después de un reinicio. El estado en memoria empieza vacío al arrancar y se vuelve a poblar con la ingesta.

El proyecto guarda el histórico en un archivo SQLite, que no requiere desplegar un servidor de base de datos. Si aumentaran la concurrencia o el número de nodos, podría valorarse una base de datos como PostgreSQL. Son características y posibilidades de estas tecnologías; el código no permite saber qué motivos personales llevaron a elegirlas.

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

Si RadarDeTrenes falla, el cliente reintenta las llamadas afectadas por errores de transporte, 429 o 5xx y registra los errores. La API puede seguir mostrando el último estado guardado, aunque los datos queden desactualizados. El estado de la ingesta y su último error se consultan en `/api/status` o `/api/system`. `/api/health` solo confirma que responde el proceso, no que la fuente externa esté disponible. Si el proceso acaba de arrancar sin una ingesta exitosa, el estado operativo estará vacío: el histórico SQLite no lo reconstruye.

**Tecnologías utilizadas.** FastAPI integra las rutas HTTP con los modelos de petición Pydantic, valida la consulta del chat y genera la documentación interactiva de la API en `/docs`. Para el mapa se usa Leaflet, que representa posiciones y marcadores en el navegador; la interfaz carga la librería desde un CDN y usa teselas de OpenStreetMap.

Para recuperar procedimientos se usa TF-IDF con similitud coseno. La búsqueda se ejecuta localmente y los fragmentos conservan documento y sección para poder citarlos. Como depende del vocabulario compartido, puede perder resultados cuando la consulta usa otras palabras. Los embeddings serían otra opción para la búsqueda semántica, pero el código no permite saber si se compararon ambas alternativas antes de elegir.

Prometheus recoge por *scraping* las métricas expuestas en `/metrics` y Grafana las presenta en un dashboard aprovisionado desde archivos. Docker Compose permite levantar la aplicación, Prometheus y Grafana como un conjunto.

## 4. Detección de anomalías

Los valores predeterminados son configurables: retraso severo desde 15 minutos (`SEVERE_DELAY_MIN`), retraso crítico desde 30 (`CRITICAL_DELAY_MIN`) y agrupación mínima de 3 trenes (`CLUSTER_MIN`).

- Se crea una anomalía individual por cada tren con retraso severo; el retraso crítico aumenta su severidad.
- Hay propagación cuando al menos 3 trenes retrasados comparten el código de su próxima parada.
- Una incidencia de estación requiere al menos 3 salidas retrasadas en su tablero y que exista un aviso oficial que incluya esa estación.

En una anomalía de propagación, la severidad es **alta** si el grupo alcanza `2 * CLUSTER_MIN` trenes o más (6 con el valor predeterminado `CLUSTER_MIN=3`) y **media** si el grupo cumple el mínimo de agrupación pero no llega a ese doble umbral. La severidad de las anomalías individuales también depende de los umbrales configurados: es alta desde el retraso crítico y media entre el retraso severo y el crítico.

La lógica está en `app/analysis/anomalies.py`. El histórico también permite detectar una desviación del porcentaje de retrasos respecto de snapshots recientes.

## 5. Agente y guardarraíles

El agente, en `app/agents/rail_agent.py`, tiene herramientas de solo lectura para consultar estado y anomalías, buscar un tren, buscar servicios entre dos estaciones y recuperar procedimientos. `_plan` selecciona las herramientas mediante reglas, tanto en modo reglas como en modo LLM. Con los resultados, `_render` redacta la respuesta determinista; si hay `LLM_API_KEY`, el modelo solo redacta a partir de esos resultados. Ante un error del LLM, se utiliza la respuesta por reglas. Las respuestas redactadas por el LLM incluyen un aviso de que la información es orientativa.

La selección de herramientas queda determinada por reglas y sigue el mismo plan en ambos modos. El LLM no elige las operaciones: redacta una respuesta a partir de los resultados obtenidos.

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

El mapa usa teselas de OpenStreetMap y círculos como marcadores. La función `colorFor` de `app/static/app.js` asigna verde azulado a retrasos menores de 15 minutos, naranja desde 15 y rojo desde 30. Estos límites están escritos en JavaScript: coinciden con los valores predeterminados del backend, pero no cambian automáticamente si se modifica su configuración.

La lista de anomalías usa rojo para la severidad `alta` y naranja para `media`, según los estilos de `app/static/index.html`. Si falla la petición del tablero de una estación, por ejemplo porque aún no hay datos, la interfaz muestra «Sin datos de esta estación todavía». Si la petición responde correctamente con una lista vacía, muestra las cabeceras sin filas.

## 8. Métricas y Grafana

`app/metrics.py` publica, entre otras, estas métricas:

- Sistema: `ccf_http_requests_total`, `ccf_http_request_seconds`, `ccf_upstream_requests_total`, `ccf_ingest_errors_total`, `ccf_ingest_last_success_timestamp_seconds`, `ccf_agent_requests_total` y `ccf_llm_tokens_total`.
- Red: `ccf_trains_in_circulation`, `ccf_trains_delayed`, `ccf_network_delayed_percent` y `ccf_active_anomalies`.

`ccf_llm_tokens_total` lleva la etiqueta `kind`, con valores `prompt` y `completion`. En modo reglas no se llama al LLM y, por tanto, no se consumen tokens: que el contador esté en cero es lo esperado si no hubo llamadas LLM exitosas en ese proceso. Es un contador acumulado, por lo que puede ser mayor que cero si el LLM se usó antes, aunque la consulta actual haya seguido el modo reglas.

El dashboard `grafana/dashboards/centro_control.json` tiene 11 paneles. Docker Compose aprovisiona el dashboard y el datasource de Prometheus. Algunas consultas usan `or vector(0)`: si un contador nunca se ha incrementado, Prometheus puede no tener una serie que mostrar; la expresión añade un cero para que el panel no quede vacío.

## 9. Docker, CI y pruebas

`docker compose up --build` levanta tres servicios: la aplicación, Prometheus y Grafana. Para conectar Ollama desde la aplicación en Docker se usa `DOCKER_LLM_BASE_URL` (por defecto, `http://host.docker.internal:11434/v1`); `localhost` dentro del contenedor apunta al propio contenedor, no al ordenador anfitrión. La configuración de Docker usa `llama3.2:1b` como modelo predeterminado.

El workflow `.github/workflows/ci.yml` se ejecuta en `push` y `pull_request`. El trabajo de pruebas usa Python 3.12 y `pytest -q`; el trabajo Docker construye la imagen después de que pasen las pruebas. El resultado de cada ejecución y sus posibles reintentos se puede consultar en la pestaña Actions del repositorio.

El repositorio contiene 19 pruebas: 5 en `test_agent.py`, 4 en `test_analysis.py`, 6 en `test_api.py` y 4 en `test_cleaning.py`. Cubren guardarraíles, rutas y citas; detección y resumen de anomalías; endpoints, chat y métricas; y limpieza de datos.

## 10. Incidencia y diseño

Durante el desarrollo, el CI falló por un problema relacionado con la configuración de pytest. El archivo `pytest.ini` contiene ahora la configuración que utiliza el repositorio para ejecutar las pruebas.

### Características de diseño

- **Estado en memoria e histórico separados:** las peticiones frecuentes de la interfaz y del agente leen `NetworkState`; SQLite conserva snapshots resumidos para la línea base de anomalías. No se guardan posiciones individuales ni se reconstruye el estado en memoria desde el histórico al arrancar.
- **Plan del agente determinista:** reglas eligen las herramientas de solo lectura y el LLM, si está habilitado, solo redacta a partir de sus resultados. El fallback a reglas, junto con los guardarraíles, evita que una indisponibilidad o una salida del modelo cambie el conjunto de operaciones disponibles.
- **Recuperación con citas:** TF-IDF busca entre los procedimientos locales y devuelve la fuente y la sección; puede no encontrar un texto relacionado si la consulta emplea un vocabulario diferente.
- **Despliegue opcional reproducible:** Docker Compose reúne aplicación, Prometheus y Grafana, y los archivos de aprovisionamiento cargan datasource y dashboard. El repositorio no incluye Terraform, Ansible ni otra herramienta de IaC; por eso se describe como despliegue Compose, no como infraestructura gestionada por IaC.

---

Este proyecto es una herramienta de consulta y demostración: no se conecta a señalización ni a sistemas de circulación, no ejecuta acciones y no sustituye protocolos oficiales ni decisiones operativas.
