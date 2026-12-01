# Firmware

## 1. Overview

### Responsabilidad y alcance

El firmware del ESP32-C3 automatiza la iluminación, el riego y la ventilación de un cultivo según los horarios configurados. Además:

- Sirve el portal web de configuración desde su propia flash, a través de un punto de acceso Wi-Fi propio.
- Aplica los cambios de configuración en vivo, sin reiniciar.
- Conserva la configuración en NVS entre cortes de luz.
- Opera sin internet. La conexión a una red Wi-Fi del usuario es opcional y, por ahora, no se usa para enviar datos (ver [sección 10](#10-backend-connectivity)).

### Plataformas de firmware

Existen dos implementaciones con el mismo comportamiento objetivo:

| Implementación | Ubicación | Rama | Estado |
|---|---|---|---|
| Arduino-ESP32 | `ESP32_controller/` | `main` | Estable. Es la que describe este documento |
| ESP-IDF | `firmware/` | `esp-idf-migration` | En desarrollo |

Las diferencias están en la [sección 12](#12-firmware-implementations).

### Relación con el hardware y el portal

- **Hardware:** pines, PWM, etapa de potencia y RTC están en [`HARDWARE.md`](HARDWARE.md). `Constants.h` es la fuente de verdad de pines y límites.
- **Portal:** una página HTML única, generada como `mainForm.h` y servida por el firmware. Su diseño está en [`ARCHITECTURE.md`](ARCHITECTURE.md).
- **API:** rutas, payloads y errores están en [`API-device.md`](API-device.md).
- **Validación:** el navegador y el firmware aplican las mismas reglas, contando por carácter UTF-8 ([`ARCHITECTURE.md` § Reglas de validación](ARCHITECTURE.md#reglas-de-validación-deben-coincidir-front--firmware)).

## 2. Firmware architecture

### Organización del código

| Archivo | Contenido |
|---|---|
| `ESP32_controller.ino` | Punto de entrada: `setup()`, `loop()`, rutas HTTP y handlers |
| `Plant.h` / `Plant.cpp` | Lógica del cultivo: validación de payloads, persistencia, PWM y relés, RTC, sesión y Wi-Fi |
| `Constants.h` | Pines, PWM, límites de validación, TTL de sesión, enums de estado y de error |
| `utils.h` / `utils.cpp` | Auxiliares: PBKDF2, hex, BCD, conteo UTF-8 y aritmética de fechas |
| `sensible.h` | Credenciales del AP. No se versiona |
| `mainForm.h` | Portal embebido. Se genera desde `HTML/mainForm.html`; no se edita a mano |
| `partitions.csv` | Tabla de particiones con dos slots OTA |
| `ci.json` | Declara que el sketch requiere soporte Wi-Fi del SoC |

### Módulos principales (Plant, utils, Constants)

- **`Plant`:** existe un único objeto global, `planta`. Guarda el estado en RAM (configuración, nombre de la planta, ancla del cultivo, hora, sesión e intento de Wi-Fi) y expone las operaciones que usan los handlers.
- **`utils`:** PBKDF2-HMAC-SHA256 sobre `mbedtls/md.h`, comparación en tiempo constante, conversión BCD del RTC, validación UTF-8 y `daysSinceEpoch()`.
- **`Constants.h`:** además de pines y límites, define `deviceOn`/`deviceOff` (polaridad de las salidas), `firmwareVersion`, los intervalos del `loop()` y la política de bloqueo de login.

### Modelo de ejecución (setup() / loop())

Todo corre en un único task (`loopTask`). `setup()` se ejecuta una vez (ver [sección 3](#3-system-initialization-and-network)). En cada iteración de `loop()`:

- Siempre: `server.handleClient()` y `buzzerUpdate()`, seguidos de un `delay(2)` que cede la CPU al task IDLE.
- Cada `deviceUpdateInterval` (1 s): `getCurrentTime()` (único punto de I²C periódico), `turnOnDevices()` y `updateWifi()`.
- Cada `systemLogInterval` (5 s): imprime el estado por serie.

Con un solo task tocando `_currentTime` y `_systemStatus`, no hay carreras y no hace falta mutex.

### Gestión de estados y actuadores

- `_systemStatus[]` es la fuente de verdad de la configuración y de los flags. Se indexa con el enum `SystemStatus` y mide 13 bytes, dimensionado por el centinela `systemStatusCount`.
- Los actuadores son cuatro salidas digitales ON/OFF (lámpara, bomba, ventilador y buzzer) y dos canales PWM (azul y rojo). La polaridad de las salidas digitales es activa en bajo y está centralizada en `deviceOn`/`deviceOff`; el detalle eléctrico está en [`HARDWARE.md`](HARDWARE.md#polaridad-de-las-salidas-onoff-activa-en-bajo).
- `turnOnDevices()` reevalúa todos los actuadores desde el estado en RAM y la hora, sin guardar estado propio.
- Al arrancar, `allDevicesOff()` apaga todo antes de leer cualquier configuración.
- El buzzer usa una máquina de estados no bloqueante (`buzzerBeep` / `buzzerUpdate`). Los patrones están en [`HARDWARE.md`](HARDWARE.md#vocabulario-de-pitidos).

## 3. System initialization and network

### Secuencia de arranque

`setup()` hace lo siguiente, en orden:

1. `planta.begin()` inicializa los periféricos y carga la configuración desde NVS.
2. Fija `WiFi.mode(WIFI_AP_STA)` y crea el AP.
3. Comprueba que `WiFi.softAPIP()` coincida con `apGatewayIp`. Si no, avisa por serie, porque el portal no respondería.
4. Desactiva el modem-sleep (`WiFi.setSleep(false)`).
5. Si hay credenciales Wi-Fi guardadas, inicia la conexión STA.
6. Inicia el DNS captivo.
7. Registra las rutas y arranca el servidor.
8. Lee el RTC una vez y emite el pitido de arranque. Es uno corto si la hora es fiable y cuatro si no lo es.

### Inicialización de periféricos

`Plant::begin()` hace esto:

- Abre el puerto serie a 115200.
- Asocia los dos canales LEDC (1 kHz, 8 bits) a los pines azul y rojo.
- Configura como salida la lámpara, la bomba, el ventilador y el buzzer.
- Silencia el buzzer y apaga todos los actuadores.
- Lee la MAC y arranca el bus I²C (`Wire`).
- Carga la configuración desde NVS (ver [sección 6](#6-configuration-and-persistence)).

La inicialización no va en el constructor: `Plant planta;` es global y su constructor corre antes de que el framework termine de preparar los periféricos, con lo que la configuración de GPIO o LEDC podría fallar sin avisar.

### Access Point y captive portal

- El AP se llama `SmartPlant` y usa WPA2-PSK. SSID y contraseña viven en `sensible.h`. La contraseña debe tener entre 8 y 63 caracteres, y en producción conviene una distinta por dispositivo.
- El DNS captivo (`DNSServer`) responde la IP del AP a cualquier dominio, y toda ruta desconocida redirige con `302` a `/`.
- **El servidor solo escucha en la IP del AP** (`apGatewayIp`, `192.168.4.1`). Ningún endpoint responde por la interfaz STA, por lo que el portal no es alcanzable desde la red del usuario. El costo es que para abrirlo hay que conectarse a la red `SmartPlant`.
- **Limitación aceptada:** `DNSServer` de Arduino escucha en todas las interfaces y no permite ligarlo a una. En la red del usuario queda un resolvedor DNS abierto de impacto bajo. Eliminarlo exigiría no levantar el DNS con el STA activo, lo que rompería el portal captivo en AP+STA.

### Modo AP+STA

El AP siempre está activo. El STA se añade solo si hay credenciales guardadas; sin ellas, el dispositivo queda como AP puro.

- La radio es única, así que AP y STA comparten canal. Al asociarse con el router, el AP migra al canal de este y los clientes del portal pueden caerse un instante. Se reconectan solos.
- `WiFi.setSleep(false)` es necesario. Con el STA habilitado, el ESP32 duerme la radio según el ciclo del STA y el AP deja de responder.

### Configuración de red

| Dato | Dónde vive |
|---|---|
| SSID y contraseña del AP | `sensible.h` (`apSsid`, `apPassword`) |
| IP del AP | `Constants.h` (`apGatewayIp`) |
| Credenciales de la red del usuario | NVS, namespace `wifi` |

La configuración de red está en `setup()`. Las operaciones en ejecución (escaneo, guardado de credenciales y observación del intento) están en `Plant`: `scanNetworks()`, `saveWifiCredentials()` y `updateWifi()`.

## 4. Crop control and scheduling

### Parámetros del cultivo

Se envían juntos en `POST /newparams`. Los rangos y errores están en [`API-device.md`](API-device.md).

| Parámetro | Clave | Valores |
|---|---|---|
| Nombre de la planta | `planta` | 3–20 caracteres |
| Interruptor general | `enable` | ON / OFF |
| Fotoperiodo | `fpOn`, `fpOff` | Hora de encendido y de apagado (0–23) |
| Lámpara | `lampara` | 0 o 1 |
| Espectros azul y rojo | `ledAzul`, `ledRojo` | 0–100 % |
| Riego | `irrH`, `irrM` | Frecuencia y duración |
| Ventilación | `ventH`, `ventM` | Frecuencia y duración |

### Control de iluminación

El fotoperiodo es una ventana por horas, `[fpOn, fpOff)`, que admite cruzar la medianoche. Dentro de la ventana, la lámpara y los dos canales PWM toman sus valores configurados. Fuera de ella se apagan los tres.

- La lámpara es una salida digital (GPIO 0), no PWM. `lampara` solo admite `0` o `1`; cualquier otro valor se rechaza con `INVALID_LAMP_VALUE`.
- Azul y rojo se reciben como 0–100 % y se escalan a 0–255 con `map()`.

### Riego y ventilación

Ambos actuadores usan la misma función, `manageDevice()`. Se enciende cuando coinciden dos condiciones:

- `epochHours % frecuencia == 0`, donde `epochHours` es un contador continuo de horas derivado del RTC (`días desde epoch × 24 + hora`).
- El minuto actual es menor que la duración configurada.

Como el contador no se reinicia a medianoche, el mismo cálculo cubre intervalos de horas y de varios días. Además es *stateless*: todo se recalcula del reloj, así que sobrevive a cortes de luz sin derivar.

La fase del intervalo la fija `epochHours`, no el momento en que se configuró. Con frecuencia semanal, por ejemplo, la activación cae siempre en el mismo punto de la semana.

### Frecuencias y duraciones

La frecuencia es el **intervalo en horas** entre activaciones, no "veces por día". Los valores válidos son los de `validFrequencies` en `Constants.h`:

| Valor | Significado |
|---|---|
| `0` | Apagado |
| `1`, `2`, `3`, `4`, `6`, `8`, `12` | Cada N horas |
| `24` | Diario |
| `48` | Cada 2 días |
| `72` | Cada 3 días |
| `168` | Semanal |

- **Duración:** 0–59 minutos por activación. Si la frecuencia es mayor que 0, debe ser de al menos 1; con 0 el dispositivo nunca encendería y la interfaz mostraría un riego que no ocurre. La regla es asimétrica: frecuencia 0 con duración mayor que 0 es válida, para conservar la duración mientras está apagado.
- **Tope:** 255 (`uint8_t`). Un intervalo mayor a unos 10 días exigiría ampliar `validFrequencies` y `_systemStatus` a `uint16_t`.
- **Sincronía con el portal:** si `validFrequencies` cambia, hay que actualizar las `<option>` y la constante `VALID_FREQUENCIES` de `HTML/mainForm.html`.

### Master switch

`enable` se guarda como `systemEnable`. Con el valor en OFF, `turnOnDevices()` llama a `allDevicesOff()` y termina: no se acciona ningún actuador, aunque el fotoperiodo o el intervalo indiquen lo contrario. Tiene prioridad sobre el resto y se aplica de inmediato. La edad del cultivo sigue avanzando, porque se deriva del calendario.

### Edad del cultivo

`dia` y `semana` son de solo lectura y no se guardan: se derivan del RTC.

- **Ancla:** el primer `POST /newparams` con fecha válida guarda `cropStart` (días desde epoch) en NVS. Se escribe una sola vez, así que editar parámetros después no reinicia la edad ni desgasta la flash.
- **Cálculo:** `dia = hoy − cropStart + 1` (el día del ancla es el día 1) y `semana = (dia − 1) / 7 + 1`.
- **Sin dato:** antes de anclar, o si el RTC no es fiable, ambos valen `0`.
- **Apagado:** el cultivo sigue envejeciendo con el equipo apagado, porque no hay un contador que se pierda.

## 5. Time management

### RTC DS3231

El scheduling depende por completo del DS3231, que va por I²C en la dirección `0x68` (GPIO 8 para SDA y 9 para SCL). El `loop()` lo lee una vez por segundo y es el único punto de I²C periódico, para no compartir el bus `Wire` con otras tareas. Los detalles de conexión están en [`HARDWARE.md`](HARDWARE.md#temporización-con-rtc).

### Sincronización de hora

La hora no se configura con botones. En cada `POST /newparams` el navegador manda su fecha y hora, y el firmware las escribe en el RTC con `setCurrentTime()` y baja el bit OSF. Ese mismo `/newparams` ancla el cultivo la primera vez (ver [Edad del cultivo](#edad-del-cultivo)).

### Validación del reloj

Una lectura se considera fiable solo si cumple tres condiciones (`Plant::getCurrentTime`):

1. El chip responde por I²C y entrega los 7 registros de tiempo.
2. Los valores están en rango (`seg` y `min` ≤ 59, `hora` ≤ 23, `diaSem` 1–7, `dia` 1–31, `mes` 1–12, `anio` ≤ 99).
3. El bit **OSF** (*Oscillator Stop Flag*, registro `0x0F` bit 7) está en 0.

El chequeo de rangos no basta: un DS3231 sin batería arranca en `2000-01-01 00:00:00`, que cumple todos los rangos. El OSF es la única señal que distingue una hora fijada por el usuario de un valor por defecto. El chip lo levanta cuando el oscilador se detuvo.

Al convertir de BCD se enmascaran los bits de control: segundos `& 0x7F`, horas `& 0x3F` y mes `& 0x1F`.

### Modo seguro y recuperación

Con `_rtcValid == false`:

- `turnOnDevices()` apaga todos los actuadores (el mismo `allDevicesOff()` del master switch).
- `dia` y `semana` valen `0`, y `/getparams` reporta `rtcValid: false`.
- El portal muestra el estado **"En espera"** en lugar de "Activo", y `dia`/`semana` como `—`.
- El log serie no lo indica de forma explícita; se deduce de la fecha del encabezado (un RTC sin hora imprime algo como `01/01/00`).

**Recuperación:** guardar parámetros con `POST /newparams`, que escribe la hora y limpia el OSF. No hace falta una acción especial. En un equipo nuevo este estado es el normal hasta el primer `/newparams`, y es también la causa más probable de un equipo que "no hace nada" con la pila del RTC agotada.

**Pendiente:** distinguir *configuración pendiente* de *hardware degradado*. Si el cultivo nunca se ancló, es un arranque normal; si ya estaba anclado y se perdió la hora, la pila está agotada. El firmware tiene los dos datos (`_rtcValid` y `_cropStartDay`), pero aún no expone esa distinción.

## 6. Configuration and persistence

### Parámetros en RAM

La configuración en marcha vive en `_systemStatus[]`, junto con `_plantName` y `_cropStartDay`. Se carga desde NVS en `begin()`. El token de sesión y los datos de bloqueo de login también están en RAM, pero nunca se persisten.

### Persistencia NVS

Se guarda en NVS lo que debe sobrevivir a un corte de luz: la configuración del cultivo, el ancla `cropStart`, el nombre de la planta, la cuenta de usuario y las credenciales Wi-Fi.

No se guarda, a propósito:
- **Token de sesión y bloqueo de login:** solo RAM. Un reinicio los invalida sin nada que limpiar.
- **Edad del cultivo:** se deriva de `cropStart` y el RTC.
- **Estado de los actuadores y validez del RTC:** se recalculan cada segundo.
- **Versión del firmware:** es la constante `firmwareVersion` de `Constants.h`, para que cada binario reporte lo que realmente es tras un OTA. Hay que subirla en cada release que se distribuya por OTA.
- **Hora:** vive en el RTC.

### Namespaces y estructura de datos

| Namespace | Clave | Contenido | `/newcrop` | Reset |
|---|---|---|---|---|
| `system` | `systemStatus` | Blob de 13 bytes con los flags y parámetros del cultivo | Parcial: reinicia parámetros y `systemEnable`; conserva `hasRegisteredUser` y `hasWifiCredentials` | Sí |
| `system` | `cropStart` | Ancla de la edad del cultivo | Sí | Sí |
| `plantData` | `plantName` | Nombre de la planta | Sí | Sí |
| `config` | `username` | Nombre de usuario | No | Sí |
| `config` | `pwSalt` | Salt de 16 B en hex, aleatorio por registro | No | Sí |
| `config` | `pwHash` | PBKDF2-HMAC-SHA256 en hex (32 B) | No | Sí |
| `wifi` | `ssid` | SSID de la red del usuario | No | Sí |
| `wifi` | `pass` | Contraseña de esa red, en texto plano | No | Sí |

**Cuidado al editar el enum `SystemStatus`:** el blob se guarda por índice, no por nombre. Renombrar es seguro, pero insertar, quitar o reordenar reinterpreta los datos guardados. Cambiar la cantidad de campos cambia el tamaño del blob, y `Preferences::getBytes` no copia nada si lo guardado es más grande que el buffer, así que la configuración se leería en ceros sin ningún error. Por eso, al cambiar campos se borra la flash antes de cargar el firmware.

### Aplicación en vivo

`POST /newparams` no reinicia el equipo. Al final de `validateCropParameters()`:

1. Los datos validados se vuelcan en `_systemStatus[]` y `_plantName`.
2. Se escribe la hora del navegador en el RTC.
3. Se persiste en NVS (`system` y `plantData`).
4. `turnOnDevices()` aplica la configuración al instante.

Tras un corte de luz, `begin()` recarga `_systemStatus` desde NVS y el `loop()` lo reaplica en segundos.

### Nuevo cultivo y factory reset

Son dos operaciones distintas a propósito. Una se hace en cada cosecha; la otra es una vía de recuperación.

| | `POST /newcrop` | `**reset**` en `/authusercredentials` |
|---|---|---|
| Para qué | Terminar una cosecha y empezar otra | Recuperar el equipo (p. ej., contraseña olvidada) |
| Autenticación | Token obligatorio | Ninguna |
| Interfaz aceptada | Cualquiera | Solo el AP |
| Borra cultivo (nombre, ancla, parámetros) | Sí | Sí |
| Borra cuenta de usuario | No | Sí |
| Borra credenciales Wi-Fi | No | Sí |
| En la interfaz | Botón con confirmación | Palabra mágica en el campo de contraseña |

- **Por qué el reset no pide token:** existe para cuando no se puede iniciar sesión, así que exigirlo lo volvería inútil. Su única barrera es la cercanía física, y por eso solo se acepta por el AP. El handler compara `server.client().localIP()` con `WiFi.softAPIP()` y responde `RESET_REQUIRES_AP` (403) si no coinciden; sin IP de AP válida, deniega. Hoy la comprobación es redundante, porque el servidor solo escucha en el AP, y se conserva como defensa en profundidad.
- **Qué hace el reset:** `hardReset()` borra todos los namespaces (`system`, `plantData`, `config` y `wifi`), limpia las copias en RAM de la red y la sesión, y reinicia el ESP32. Se intercepta en `authUserCredentials()` antes de comparar credenciales. Como borra también la Wi-Fi, tras un reset hay que reconfigurarla.
- **Límite:** quien conozca la contraseña del AP puede resetear sin credenciales. Endurecerlo exigiría hardware, como un botón físico, y queda como opción si se revisa el PCB.

## 7. Web services and authentication

### Servidor HTTP

El `WebServer` de Arduino escucha en el puerto 80, ligado a la IP del AP. Las rutas, con los detalles en [`API-device.md`](API-device.md):

| Ruta | Handler | Token |
|---|---|---|
| `GET /` | `handleRoot` | No |
| `GET /getparams` | `handleGetParameters` | Opcional (`?token=`, para `sessionValid`) |
| `POST /usercredentials` | `handleUserCredentials` | No (devuelve token) |
| `POST /authusercredentials` | `handleAuthUserCredentials` | No (devuelve token) |
| `POST /newparams` | `handleNewParameters` | Sí |
| `POST /newcrop` | `handleNewCrop` | Sí |
| `GET /wifiscan` | `handleWifiScan` | No |
| `POST /wificredentials` | `handleWifiCredentials` | Sí |
| `POST /otaupdate` | `handleOtaUpdate` / `handleOtaUpload` | Sí (header `Authorization`) |
| `GET /exit` | `handleExit` | No (invalida la sesión) |
| Cualquier otra | `handleNotFound` | `302` a `/` |

`handleRoot` entrega el portal comprimido con gzip (`mainForm_gz`) desde flash con `send_P`, sin copiarlo a un `String` temporal. Ver [`ARCHITECTURE.md`](ARCHITECTURE.md#servir-el-html-comprimido-gzip). El servido gzip está verificado por round-trip del artefacto y falta probarlo en hardware.

### Comunicación con el portal

Las rutas de acción (`/usercredentials`, `/authusercredentials`, `/newparams`, `/exit`) responden JSON `{"status": <bool>, "message": "<texto>"}`: `200` en éxito, `400` en error de validación y `401` cuando el token falta o expiró (`INVALID_SESSION`). El mapeo de estado a mensaje está en `buildHttpResponse()`. Al hacer login o registrarse, la respuesta incluye además `token`.

`/getparams` es la excepción: devuelve los parámetros directamente, siempre con `200` y sin sobre. Incluye `hasRegisteredUser`, `rtcValid`, `wifiConnected`, `wifiSsid`, `firmwareVersion` y, si se envió un token, `sessionValid`.

### Sesiones y tokens

- **Token:** 128 bits en hex (`esp_random()`), emitido al hacer login o registrarse.
- **Vigencia:** TTL fijo de 30 minutos (`SESSION_TTL_MS`) contados desde el login. La actividad no lo renueva.
- **Una sola sesión:** un login nuevo sobrescribe el token anterior.
- **Solo en RAM:** un corte de luz, un crash, `**reset**` o `GET /exit` (`clearSession()`) lo invalidan. La expiración se mide con `millis()`, con una resta con signo a prueba del desbordamiento del contador, para no depender del RTC.
- **Validación:** `isSessionValid()` compara longitud, coincidencia y expiración, y no renueva.
- **Transporte:** en el body para `/newparams`, `/newcrop` y `/wificredentials`; en la query para `/getparams`; en el header `Authorization: Bearer` para `/otaupdate`.

### Registro y autenticación

El primer arranque registra un usuario con `POST /usercredentials`. Las reglas de usuario y contraseña están en [`ARCHITECTURE.md`](ARCHITECTURE.md#reglas-de-validación-deben-coincidir-front--firmware).

- **Contraseña:** no se guarda ni se conserva en RAM. Se almacenan un salt aleatorio de 16 B y la clave derivada con PBKDF2-HMAC-SHA256 (`config/pwSalt` y `config/pwHash`).
- **Implementación:** usa `mbedtls_md_hmac()` de `mbedtls/md.h`, no `mbedtls_pkcs5_pbkdf2_hmac()`, porque la firma de esta última cambió entre mbedTLS 2.x y 3.x. Con `dkLen` = 32 (el tamaño de SHA-256), PBKDF2 se reduce a un solo bloque.
- **Comparación:** en tiempo constante (`constantTimeEquals`).
- **Fail-closed:** si `pwSalt` o `pwHash` faltan o están corruptos, ningún login coincide y el equipo solo se recupera con el reset de fábrica.
- **Pendiente de calibrar:** `pbkdf2Iterations` está en 20 000 como punto de partida. El login bloquea `handleClient()` mientras deriva (un solo núcleo a 160 MHz), así que hay que cronometrarlo en la placa.

### Protección de endpoints

- Las rutas que modifican el equipo exigen token (ver la tabla del [Servidor HTTP](#servidor-http)).
- El reset y la OTA solo se aceptan por el AP.
- La confidencialidad del token la aporta el WPA2 del AP. No hay TLS dentro del enlace, así que quien conozca la contraseña del AP podría capturar el token. De ahí la recomendación de una contraseña por dispositivo.

### Rate limiting

`POST /authusercredentials` aplica un bloqueo progresivo, con el estado en RAM (`_failedLogins`, `_lockoutUntil`) y la política en `Constants.h`:

- Los primeros 5 fallos consecutivos (`loginMaxAttempts`) no se castigan.
- Del quinto en adelante, la espera empieza en 5 s y se duplica con cada fallo hasta un tope de 5 min: 5, 10, 20, 40, 80, 160 y 300 s.
- Un login correcto limpia el contador. Expirar la ventana no lo limpia.

**El orden de las comprobaciones importa:**
1. `**reset**` se evalúa antes del bloqueo, para que quien olvide la contraseña no se quede sin salida.
2. El bloqueo se evalúa antes de derivar el hash, porque cada PBKDF2 bloquea el único núcleo y un atacante bloqueado no debe poder seguir consumiéndolo.

El estado se guarda en RAM para no desgastar la flash ni crear un bloqueo persistente. Un corte de energía reinicia el contador, así que esto frena scripts que insisten, no a alguien con acceso físico.

## 8. Wi-Fi management

### Configuración STA

El STA se configura desde el portal, con una vista que exige sesión vigente. Las credenciales viven en el namespace `wifi`, y el flag `hasWifiCredentials` decide si `setup()` levanta el STA al arrancar. La SSID admite hasta 32 caracteres, y la contraseña 8–63 o vacía (red abierta).

### Escaneo de redes

`GET /wifiscan` es asíncrono. Arranca el escaneo y responde `{scanning: true, networks: []}` al instante; el portal consulta el mismo endpoint hasta recibir `{scanning: false, networks: [{ssid, rssi, secure}]}`. La lista trae las 5 redes más fuertes sin SSID repetidos (conserva la de mayor RSSI) y omite las SSID vacías. Durante el escaneo, el AP puede perder algún paquete porque la antena es una sola.

### Conexión no bloqueante

`POST /wificredentials` valida el token y los campos, y solo arranca el intento (`WiFi.disconnect()` y `WiFi.begin()`), respondiendo `STATUS_OK` ("intento iniciado"). Esperar la conexión dentro del handler congelaría `handleClient()`. El portal confirma por polling a `/getparams` (`wifiConnected`) cada 1.5 s durante unos 15 s.

### Persistencia de credenciales

`updateWifi()`, llamado desde `loop()`, es el único punto que guarda las credenciales. Solo lo hace cuando un intento pendiente (`_wifiPending`) llega a `WL_CONNECTED`. Así, una contraseña incorrecta nunca queda guardada y el dispositivo no entra en un bucle de reintentos fallidos tras reiniciar. La contraseña se guarda en texto plano.

### Reconexión

Si hay credenciales guardadas al arrancar, `setup()` activa `setAutoReconnect(true)` y la reconexión tras un corte queda a cargo del framework. El firmware no tiene lógica propia de reintentos.

## 9. Firmware update (OTA)

### OTA local

El usuario sube el `.bin` desde su teléfono por la red del AP, sin internet. Es local, por HTTP dentro del enlace WPA2 y sin firma criptográfica.

**Estado:** implementado en el firmware (`POST /otaupdate`, librería `Update`) y en el cliente de los dos portales (vistas `ota` y `flashing`, subida `multipart` con barra de progreso). Falta probar el flujo completo en hardware: hasta ahora el endpoint se ejercitó con `curl` y el cliente con el mock del preview.

Flujo del endpoint:
1. Valida el token del header `Authorization: Bearer` en `UPLOAD_FILE_START`, antes de escribir un solo byte, y rechaza con `401` sin recibir el archivo. Requiere `server.collectHeaders()` en `setup()`.
2. Acepta solo peticiones por el AP (`403` en otro caso).
3. Escribe en streaming con `Update.begin(UPDATE_SIZE_UNKNOWN)`, `Update.write()` y `Update.end(true)`, sin necesitar el binario completo en RAM.
4. Responde `500` con `{message}` ante cualquier fallo y deja intacto el firmware en ejecución.
5. Al terminar bien, reinicia con `ESP.restart()`. El AP desaparece un momento y el cliente reconecta.

`firmwareVersion` se expone en `/getparams`, de modo que la vista OTA puede mostrar la versión instalada.

### Tabla de particiones

El proyecto fija su tabla en `partitions.csv`, sin depender del esquema del IDE:

| Partición | Offset | Tamaño |
|---|---|---|
| `nvs` | `0x9000` | 20 KB |
| `otadata` | `0xE000` | 8 KB |
| `app0` (`ota_0`) | `0x10000` | ~1.94 MB |
| `app1` (`ota_1`) | `0x200000` | ~1.94 MB |

- La librería `Update` escribe el binario nuevo en el slot inactivo, así que hacen falta los dos slots. Sin ellos, `Update.begin()` falla.
- `ota_0` debe estar en `0x10000`, el offset estándar del core Arduino-ESP32. Si la tabla declara otro offset y el IDE flashea en `0x10000`, el bootloader falla con `No bootable app partitions`.
- Instalar esta tabla reescribe el layout de la flash y borra la NVS: hay que registrar de nuevo el usuario. En Arduino IDE se selecciona el esquema de partición personalizado para que use `partitions.csv`.
- No hay sistema de archivos: el portal va embebido en el binario.

### Autenticación e integridad

- **Autenticación:** token en header, solo por el AP (ver [Protección de endpoints](#protección-de-endpoints)).
- **Integridad:** `Update` valida el *magic byte* de la imagen ESP32, así que rechaza un archivo que no sea firmware.
- **Sin firma:** acepta cualquier `.bin` válido de quien tenga sesión y esté en el AP.

### Limitaciones y rollback

**Pendiente (riesgo conocido):** no hay rollback automático. `Update.end(true)` valida que el `.bin` sea una imagen estructuralmente válida, pero no que arranque en este C3 (un binario de otra variante o con un bug de arranque la pasa). El firmware reinicia a la imagen nueva sin marcarla como válida, así que si no arranca hay que reflashear por USB. El doble slot es el prerequisito del rollback, pero el mecanismo no está activado en Arduino. Mitigaciones, por prioridad:

1. **Barata, sin rollback:** el cliente envía el SHA o MD5 y el firmware lo fija con `Update.setMD5(...)`, de modo que `Update.end()` falla si no coincide.
2. **Completa:** marcar la app como válida tras un arranque sano (`esp_ota_mark_app_valid_cancel_rollback()`) y activar `CONFIG_BOOTLOADER_APP_ROLLBACK_ENABLE`. Es de primera clase en ESP-IDF y encaja en la migración (ver [`ROADMAP.md`](ROADMAP.md)).

### OTA remota sobre TLS (planificada)

No implementada. Descargaría el firmware con `httpUpdate.update(clientSecure, url)` en streaming y exigiría HTTPS con CA pinning y firma del firmware (verificar `sha256` o firma del release), que es lo que distingue una OTA segura de una OTA. Las consideraciones de TLS están en la [sección 10](#consideraciones-de-tls).

## 10. Backend connectivity

El modelo de datos y los contratos del backend están en [`BACKEND.md`](BACKEND.md) y [`API-backend.md`](API-backend.md).

### Aprovisionamiento

El dispositivo se aprovisiona una sola vez, con `email + contraseña + mac` sobre TLS. Recibe un token de dispositivo, revocable, que se guarda en NVS.

### Identidad del dispositivo

La MAC identifica al dispositivo, el usuario y la contraseña autentican el aprovisionamiento, y el token se usa en todo lo demás. La contraseña solo viaja al aprovisionar.

### Autenticación

Después del aprovisionamiento, el dispositivo se autentica con su token. Si el backend lo rechaza (`401` o `403`), el dispositivo lo borra y vuelve al modo básico (sin backend), y no llama de nuevo hasta que el usuario se reprovisione.

### REST / MQTT

- **REST sobre HTTPS** para acciones puntuales: aprovisionamiento, reporte de configuración y OTA.
- **MQTT sobre TLS** para telemetría continua. Amortiza el handshake en una conexión persistente y es la opción recomendada.

**Desfase de nombres:** los campos de iluminación no se llaman igual en el portal y en el backend. Al implementar el envío de configuración habrá que mapearlos, o renombrar las columnas con una migración:

| Portal y firmware | Backend |
|---|---|
| `ledAzul` (0–100) | `led_a` |
| `ledRojo` (0–100) | `led_r` |
| `lampara` (0/1) | `led_b` |

El firmware no hace peticiones inútiles: sin Wi-Fi no hay tráfico, y sin token y sin acción del usuario guarda silencio total, sin polling de fondo.

### Consideraciones de TLS

El backend exige HTTPS. Sin TLS, `email + contraseña + mac` y el token viajarían en claro por Internet. El C3 tiene RAM y CPU limitadas (un núcleo a 160 MHz, y mucho menos heap libre con AP+STA y el servidor web activos), así que hay que dimensionarlo.

**A favor:** mbedTLS viene en el core, y el C3 acelera AES, SHA, RSA y ECC (P-256) por hardware. Los suites ECDHE con AES-GCM corren acelerados y un handshake toma cientos de ms.

**Costos a controlar:**
1. **RAM del handshake.** Cada conexión TLS reserva buffers de récord (unos 16 KB de recepción y 16 KB de envío). Mitigación: negociar *Max Fragment Length* (MFLN, RFC 6066) de 2–4 KB, si el servidor lo soporta, mantener una sola conexión TLS a la vez y vigilar `ESP.getFreeHeap()` antes del handshake.
2. **No abrir y cerrar TLS por cada mensaje.** Mantener la conexión viva, usar MQTT/TLS o reanudar la sesión.
3. **Hora válida.** El handshake falla si el reloj está mal, así que hay que tener la hora (el RTC) antes de conectar.
4. **CA pinning.** Usar `setCACert()` con el root CA del backend embebido en flash (1–2 KB), no `setInsecure()`. Sin pinning, un MITM podría suplantar el backend, algo crítico para la OTA.

### Estado de implementación

El firmware no abre ninguna conexión a un backend: no hay aprovisionamiento, ni envío de configuración o telemetría, ni OTA remota. Todo lo descrito en esta sección es diseño. Lo que sí está implementado del lado del backend (autenticación y provisión) está en [`ROADMAP.md`](ROADMAP.md#estado-actual).

## 11. Build and deployment

### Dependencias

- Core **Arduino-ESP32** (`WiFi`, `WebServer`, `DNSServer`).
- **ArduinoJson** v6 (API `StaticJsonDocument`).
- `Wire` y `Preferences`.
- mbedTLS (`mbedtls/md.h`), incluido en el core.

### Configuración de compilación

- Placa: ESP32-C3, en Arduino IDE o `arduino-cli`.
- Crear `ESP32_controller/sensible.h` con `apSsid` y `apPassword`. El archivo no se versiona.
- Seleccionar el esquema de partición personalizado, para que use `partitions.csv`.
- No editar `mainForm.h` a mano: se regenera desde `HTML/mainForm.html` con `HTML/scripts/gen_mainform.py` ([`ARCHITECTURE.md`](ARCHITECTURE.md#flujo-de-trabajo-del-portal-regenerar-y-promover)).
- Subir `firmwareVersion` en `Constants.h` antes de cada release que se distribuya por OTA.

### Compilación y flasheo

1. Crear `sensible.h`.
2. Compilar y flashear el sketch `ESP32_controller/` a la placa ESP32-C3.
3. Conectarse a la red `SmartPlant`. El portal captivo abre el formulario.

No hay test runner: la validación se hace en hardware o a mano. Tras regenerar `mainForm.h`, conviene un `node --check` sobre el `<script>` del fuente para confirmar que la limpieza de comentarios no rompió la sintaxis.

### Consideraciones sobre particiones y NVS

- Flashear con `partitions.csv` por primera vez reescribe el layout y borra la NVS (usuario, Wi-Fi, configuración y `cropStart`).
- Cambiar el enum `SystemStatus` cambia el tamaño del blob guardado. En ese caso hay que borrar la flash antes de cargar el firmware (ver [Namespaces y estructura de datos](#namespaces-y-estructura-de-datos)).

## 12. Firmware implementations

### Arduino-ESP32

Es la implementación estable y la que se flashea hoy (`ESP32_controller/`, rama `main`). Corre sobre el core Arduino-ESP32, que a su vez usa ESP-IDF por debajo. Todo este documento la describe.

### ESP-IDF

Es la migración a ESP-IDF puro (`firmware/`, rama `esp-idf-migration`), en desarrollo: las fases 0 a 3 están escritas, aún sin build ni flasheo en hardware. Reimplementa el firmware módulo por módulo, usando el Arduino como especificación de referencia. El avance por fase está en [`ROADMAP.md`](ROADMAP.md#plan-de-migración-a-esp-idf) y en `firmware/README.md` (solo en esa rama).

### Diferencias entre implementaciones

Cambia la capa de framework. La lógica de `Plant` y `utils` no depende de Arduino y se porta casi sin cambios.

| Arduino-ESP32 | ESP-IDF |
|---|---|
| `Preferences` | `nvs_flash` / API `nvs` |
| `Wire` | `driver/i2c_master.h` |
| `ledcAttachChannel`, `pinMode`, `digitalWrite` | `driver/ledc.h`, `driver/gpio.h` |
| `WiFi.*` | `esp_wifi` + `esp_netif` |
| `DNSServer` | Servidor DNS captivo propio |
| `WebServer` | `esp_http_server` |
| `String` | `std::string` / `char[]` |

Diferencias deliberadas de comportamiento:
- **DNS captivo:** en ESP-IDF es código propio (`captivedns.cpp`) y se liga solo a la IP del AP, así que no responde por la interfaz STA. En Arduino, `DNSServer` escucha en todas las interfaces (ver [Access Point y captive portal](#access-point-y-captive-portal)).
- **Rollback de OTA:** es de primera clase en ESP-IDF y está pendiente en Arduino (ver [Limitaciones y rollback](#limitaciones-y-rollback)).

### Criterios de paridad funcional

La implementación ESP-IDF debe comportarse igual que la Arduino frente al portal y al usuario:

- Mismo contrato de [`API-device.md`](API-device.md).
- Mismas reglas de validación y de seguridad (PBKDF2, bloqueo de login, reset solo por el AP).
- Mismo scheduling *stateless* y mismo manejo del bit OSF del RTC.
- Misma sesión por token.

Cada hito se verifica en hardware antes de pasar al siguiente, y las diferencias deliberadas se documentan en este documento.
