# Proyecto ESP32-CAM con PIR, web UI y envio a IA

Firmware base para `ESP32-CAM` tipo `AI-Thinker` sobre `ESP-IDF`, pensado para un flujo realista en `ESP32` clasico:

- activacion por sensor PIR
- disparo manual desde pagina web
- captura por rafaga de imagenes JPEG
- envio HTTP/HTTPS de cada imagen a un backend de IA
- configuracion web de parametros de captura

No intenta grabar video real para IA en el modulo `ESP32-CAM` clasico. La estrategia implementada es la recomendada para este hardware: snapshots o rafagas JPEG por evento.

## Que incluye

- `esp32-camera` para captura JPEG
- `esp_http_server` para interfaz web y API local
- `esp_http_client` para envio a la nube
- `NVS` para guardar configuracion
- `Wi-Fi SoftAP` para acceder a la configuracion sin depender de otra red

## Flujo de trabajo

1. El equipo crea un punto de acceso `ESP32-CAM-AI`
2. Entras desde el navegador a `http://192.168.4.1`
3. Ajustas resolucion, calidad, cantidad de imagenes, intervalo, cooldown y URL de IA
4. Disparas manualmente o esperas al sensor PIR
5. El equipo captura una rafaga y envia cada frame por `HTTP POST`
6. El ultimo resultado recibido queda visible en la pagina

## Parametros configurables por web

- `frame size`
- calidad JPEG
- cantidad de imagenes por evento
- intervalo entre imagenes
- cooldown del PIR
- habilitar o deshabilitar PIR
- URL del servicio de IA
- token `Bearer` opcional

## Modo de envio a IA

Cada imagen se envia como `POST` con `Content-Type: image/jpeg`.

Encabezados agregados:

- `X-Event-Id`
- `X-Frame-Index`
- `X-Trigger-Source`
- `Authorization: Bearer ...` si configuraste token

Esto permite conectar el firmware a un backend propio que llame luego a OpenAI u otro servicio de vision.

## Pin del sensor PIR

El ejemplo usa `GPIO13` como entrada del PIR. Si tu cableado necesita otro pin, cambia `PIR_GPIO` en [main/main.c](C:/esp_projects/camara_v_1/main/main.c:34).

## Compilar

```bash
idf.py set-target esp32
idf.py build
```

## Grabar y monitorear

```bash
idf.py -p COMx flash monitor
```

## Endpoints utiles

- `GET /` pagina de control
- `GET /api/status` estado actual
- `POST /api/config` guardar configuracion
- `POST /api/trigger` disparo manual
- `GET /capture.jpg` snapshot de prueba

## Limitaciones practicas

- Este firmware sube imagenes, no video analitico real.
- Si tu backend de IA es lento, conviene bajar resolucion o cantidad de fotos.
- Para vision mas ambiciosa o inferencia local, suele convenir `ESP32-S3` antes que `ESP32` clasico.
# camara_v_1
