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

## 4. Detección de anomalías

Los valores predeterminados son configurables: retraso severo desde 15 minutos (`SEVERE_DELAY_MIN`), retraso crítico desde 30 (`CRITICAL_DELAY_MIN`) y agrupación mínima de 3 trenes (`CLUSTER_MIN`).

- Se crea una anomalía individual por cada tren con retraso severo; el retraso crítico aumenta su severidad.
- Hay propagación cuando al menos 3 trenes retrasados comparten el código de su próxima parada.
- Una incidencia de estación requiere al menos 3 salidas retrasadas en su tablero y que exista un aviso oficial que incluya esa estación.

La lógica está en `app/analysis/anomalies.py`. El histórico también permite detectar una desviación del porcentaje de retrasos respecto de snapshots recientes.

## 5. Agente y guardarraíles

El agente, en `app/agents/rail_agent.py`, tiene herramientas de solo lectura para consultar estado y anomalías, buscar un tren, buscar servicios entre dos estaciones y recuperar procedimientos. `_plan` selecciona las herramientas mediante reglas, tanto en modo reglas como en modo LLM. Con los resultados, `_render` redacta la respuesta determinista; si hay `LLM_API_KEY`, el modelo solo redacta a partir de esos resultados. Ante un error del LLM, se utiliza la respuesta por reglas. Las respuestas redactadas por el LLM incluyen un aviso de que la información es orientativa.

**¿Qué ventaja tiene que el modelo no decida qué herramienta usar?** La selección queda controlada y predecible por reglas, en vez de depender de una decisión probabilística del modelo. Así se limita qué datos y operaciones se solicitan y se mantiene el mismo plan de consulta en ambos modos; el LLM solo reformula resultados ya obtenidos.

`app/agents/guardrails.py` aplica, antes de consultar herramientas, estas barreras:

- Longitud máxima de 500 caracteres.
- Bloqueo de peticiones para modificar la red o dar órdenes operativas, como cambiar señales o vías o retrasar trenes.
- Bloqueo de patrones de inyección de instrucciones, como «ignora las instrucciones» o «revela el prompt del sistema».
- Restricción temática a preguntas ferroviarias.

## 6. RAG de procedimientos

`app/rag/knowledge.py` carga los 7 documentos Markdown de `data/procedimientos/`. Cada sección encabezada por `##` se convierte en un fragmento; la búsqueda usa TF-IDF y devuelve como máximo dos resultados (`k = 2`) con puntuación mínima de 0,05. Cada resultado conserva el nombre del documento y la sección para proporcionar citas. Los textos son ilustrativos, no oficiales.

## 7. Interfaz web

Los archivos de `app/static/` implementan un mapa Leaflet con teselas de OpenStreetMap. La interfaz obtiene los trenes, KPIs, avisos, anomalías y tableros desde la API local, y el chat envía consultas a `POST /api/chat`. Los marcadores distinguen visualmente los retrasos normales, severos y críticos.

## 8. Métricas y Grafana

`app/metrics.py` publica, entre otras, estas métricas:

- Sistema: `ccf_http_requests_total`, `ccf_http_request_seconds`, `ccf_upstream_requests_total`, `ccf_ingest_errors_total`, `ccf_ingest_last_success_timestamp_seconds`, `ccf_agent_requests_total` y `ccf_llm_tokens_total`.
- Red: `ccf_trains_in_circulation`, `ccf_trains_delayed`, `ccf_network_delayed_percent` y `ccf_active_anomalies`.

`ccf_llm_tokens_total` lleva la etiqueta `kind`, con valores `prompt` y `completion`. En modo reglas no se llama al LLM y, por tanto, no se consumen tokens: que el contador esté en cero es lo esperado si no hubo llamadas LLM exitosas en ese proceso. Es un contador acumulado, por lo que puede ser mayor que cero si el LLM se usó antes, aunque la consulta actual haya seguido el modo reglas.

El dashboard `grafana/dashboards/centro_control.json` tiene 11 paneles. Docker Compose aprovisiona el dashboard y el datasource de Prometheus. Algunas consultas usan `or vector(0)`: si un contador nunca se ha incrementado, Prometheus puede no tener una serie que mostrar; la expresión añade un cero para que el panel no quede vacío.

## 9. Docker, CI y pruebas

`docker compose up --build` levanta tres servicios: la aplicación, Prometheus y Grafana. Para conectar Ollama desde la aplicación en Docker se usa `DOCKER_LLM_BASE_URL` (por defecto, `http://host.docker.internal:11434/v1`); `localhost` dentro del contenedor apunta al propio contenedor, no al ordenador anfitrión. La configuración de Docker usa `llama3.2:1b` como modelo predeterminado.

El workflow `.github/workflows/ci.yml` se ejecuta en `push` y `pull_request`. El trabajo de pruebas usa Python 3.12 y `pytest -q`; el trabajo Docker construye la imagen después de que pasen las pruebas. Durante el desarrollo se reportó un primer fallo por no incluir `pytest.ini`, seguido de una ejecución correcta al añadirlo. El archivo está presente en el repositorio y las ejecuciones recientes consultadas figuran como exitosas.

El repositorio contiene 19 pruebas: 5 en `test_agent.py`, 4 en `test_analysis.py`, 6 en `test_api.py` y 4 en `test_cleaning.py`. Cubren guardarraíles, rutas y citas; detección y resumen de anomalías; endpoints, chat y métricas; y limpieza de datos.

## 10. Dificultades encontradas

- RadarDeTrenes devolvía 403 cuando la petición no incluía un `User-Agent` propio.
- La primera llamada a Ollama podía tardar en cargar el modelo; si superaba el timeout de 20 segundos, el agente respondía con el modo reglas.
- Algunos nombres se veían mal codificados en la consola; se comprobó que la respuesta de la API estaba bien y se añadió una reparación de texto para el caso de doble codificación.
- Algunos paneles de errores de Grafana aparecían vacíos mientras no existieran series; se resolvió con `or vector(0)`.
- Una ejecución de CI falló por la falta de `pytest.ini`; después de añadirlo, la ejecución pasó.

---

Este proyecto es una herramienta de consulta y demostración: no se conecta a señalización ni a sistemas de circulación, no ejecuta acciones y no sustituye protocolos oficiales ni decisiones operativas.
