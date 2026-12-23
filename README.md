
# SmartPlant — Controlador de Cultivo IoT

**Español · [English](README.en.md)**

Controlador embebido para sistemas de cultivo, basado en un **ESP32-C3 Super Mini**, diseñado para automatizar la iluminación, el riego y la ventilación. Incorpora un portal web alojado directamente en el microcontrolador, desde el cual es posible supervisar y configurar el sistema utilizando cualquier navegador, sin instalar aplicaciones ni depender de servicios externos para su funcionamiento básico.

SmartPlant busca explorar cómo la tecnología puede facilitar la producción local y sustentable de hortalizas en espacios de cultivo controlado, como invernaderos, huertos e instalaciones domésticas o urbanas. El objetivo es desarrollar una solución accesible y autónoma que contribuya al abastecimiento de alimentos frescos en pequeños hogares y comunidades.

## Características principales

- Automatización programable de iluminación, riego y ventilación.
- Portal web local con detección automática mediante captive portal.
- Configuración en tiempo real, sin reiniciar el dispositivo.
- Funcionamiento autónomo, sin dependencia de servicios en la nube.
- Reloj en tiempo real DS3231 para la programación de tareas.
- Control PWM independiente de canales LED azul y rojo (opcional).
- Conectividad Wi-Fi AP+STA y actualización OTA local.
- Arquitectura preparada para incorporar telemetría y servicios backend.

**Tecnologías**

`C++` · `ESP32-C3` · `Arduino-ESP32` · `ESP-IDF (migración)` · `Vanilla JS` · `HTML/CSS` · `mbedTLS` · `FastAPI` · `PostgreSQL` · `MQTT (planned)`

---

## Vista general

<!-- Pendiente: fotografía del prototipo y diseño de la PCB -->

| Prototipo | Portal web | Diseño de hardware |
|:---:|:---:|:---:|
| Fotografía del dispositivo | <img src="./docs/img/portal-dashboard.jpg" alt="Dashboard del portal" width="200"/> | Diseño de PCB en EasyEDA |

### Arquitectura general

```mermaid
flowchart TB
    USER["Navegador web"]

    subgraph DEVICE["ESP32-C3 · SmartPlant"]
        WIFI["Wi-Fi Access Point"]
        WEB["Servidor HTTP"]
        API["API REST / JSON"]
        FW["Firmware"]
        RTC["RTC DS3231"]
        NVS["NVS / Configuración"]

        WIFI --> WEB
        WEB <--> API
        API <--> FW
        FW <--> RTC
        FW <--> NVS
    end

    USER <-->|HTTP / JSON| WIFI

    FW --> LIGHT["Iluminación"]
    FW --> WATER["Riego"]
    FW --> FAN["Ventilación"]

    DEVICE -.->|"Conectividad futura"| BACKEND["Backend IoT"]
```

La operación principal se ejecuta localmente en el ESP32-C3. El backend constituye una ampliación independiente de la arquitectura, orientada a incorporar servicios de autenticación, telemetría y almacenamiento remoto.

---

## Contenido

1. [Funcionalidades](#funcionalidades)
   - [Iluminación](#iluminación)
   - [Riego](#riego)
   - [Ventilación](#ventilación)
2. [Portal web y configuración](#portal-web-y-configuración)
3. [Hardware](#hardware)
4. [Arquitectura del sistema](#arquitectura-del-sistema)
5. [Estado del proyecto](#estado-del-proyecto)
6. [Estructura del repositorio](#estructura-del-repositorio)
7. [Documentación](#documentación)

---

## Funcionalidades

SmartPlant automatiza tres subsistemas fundamentales para el funcionamiento de una instalación de cultivo controlado: iluminación, riego y ventilación.

Cada actuador dispone de parámetros de programación independientes, configurables desde el portal web a través de una conexión Wi-Fi local.

### Iluminación

La iluminación influye directamente en procesos como la fotosíntesis, el crecimiento y la floración, según su duración y su espectro lumínico (PAR). SmartPlant ofrece dos modalidades de control:

**1. Control de lámparas convencionales (GPIO 0)**

Permite encender y apagar una lámpara de cultivo mediante un horario programado (fotoperiodo). Es compatible con lámparas que admitan control mediante conmutación eléctrica, como LED, fluorescentes y HPS, siempre que se utilicen las interfaces eléctricas adecuadas.

**2. Control independiente de canales LED azul y rojo (GPIO 1 y 2)**

Modalidad opcional para instalaciones con iluminación LED de canales independientes (requiere hardware adicional). Permite regular la intensidad de cada canal mediante PWM, con ajustes de 0 a 100 % en intervalos de 5 %.

| Lámparas LED rojo/azul | Lámparas LED blancas | Otras lámparas |
|:---:|:---:|:---:|
| <img src="./docs/img/hyd_l.jpg" alt="Lámparas LED rojo y azul" width="180"/> | <img src="./docs/img/phi_lw.jpg" alt="Lámparas LED blancas" width="180"/> | <img src="./docs/img/phi_so.jpg" alt="Otras lámparas" width="180"/> |
| Canales independientes | Control mediante relé | Control mediante relé |

### Riego

El riego transporta los nutrientes esenciales a la planta y permite realizar la fotosíntesis. El sistema automatiza el suministro de agua mediante el encendido y apagado de una bomba o electroválvula (GPIO 10).

Su programación se basa en dos parámetros independientes:

- **Frecuencia de riego:** intervalo entre activaciones, con opciones predefinidas, desde cada hora hasta una vez por semana (168 horas).
- **Duración del riego:** tiempo durante el cual permanece activo el actuador en cada ciclo.

Los parámetros pueden ajustarse según el método de riego utilizado y las necesidades hídricas del cultivo.

Entre las instalaciones compatibles se encuentran sistemas de goteo, gravedad, NFT y aspersión, siempre que el actuador utilizado sea eléctricamente compatible con la interfaz de control.

| Goteo | Gravedad | NFT | Electroválvula |
|:---:|:---:|:---:|:---:|
| <img src="./docs/img/goteo.jpg" alt="Riego por goteo" width="200"/> | <img src="./docs/img/grav1.jpg" alt="Riego por gravedad" width="200"/> | <img src="./docs/img/NFT.jpg" alt="Método NFT" width="200"/> | <img src="./docs/img/valve.jpg" alt="Electroválvula" width="200"/> |
| Riego localizado | Alimentación por gravedad | Técnica de película nutritiva | Control de flujo |

### Ventilación

La ventilación renueva el aire del cultivo y aporta el CO₂ necesario para la fotosíntesis. El sistema controla el encendido y apagado de un ventilador o extractor (GPIO 7) mediante ciclos programables.

La configuración contempla:

- **Frecuencia de ventilación:** intervalo entre activaciones, con opciones predefinidas, desde cada hora hasta una vez por semana (168 horas).
- **Duración de la ventilación:** tiempo durante el cual permanece encendido el ventilador o extractor.

Esta modalidad permite establecer ciclos de renovación de aire según las características de la instalación y las necesidades del cultivo.

El control actual es temporizado. La regulación automática basada en mediciones de temperatura y humedad forma parte de las ampliaciones previstas.

---

## Portal web y configuración

SmartPlant incorpora un portal web alojado directamente en la memoria flash del ESP32-C3.

Al conectarse a la red Wi-Fi del dispositivo, el sistema operativo del cliente puede detectar el captive portal y abrir automáticamente la interfaz de configuración.

El frontend está desarrollado como una aplicación web autocontenida, implementada en un único archivo HTML con JavaScript vanilla, HTML y CSS, sin dependencias externas.

### Características del portal

- **Interfaz local:** no necesita conexión a Internet para las operaciones básicas.
- **Dashboard:** consulta del estado actual del sistema.
- **Autenticación:** las operaciones de modificación requieren una sesión autenticada.
- **Configuración inmediata:** los cambios se aplican sin reiniciar el dispositivo.
- **Gestión Wi-Fi:** escaneo de redes y configuración de conexión mediante AP+STA.
- **Validación compartida:** las reglas de entrada se mantienen consistentes entre el frontend y el firmware.

### Interfaz

| Dashboard | Edición de parámetros | Configuración Wi-Fi |
|:---:|:---:|:---:|
| <img src="./docs/img/portal-dashboard.jpg" alt="Dashboard del portal" width="220"/> | <img src="./docs/img/portal-edit.jpg" alt="Edición de parámetros" width="220"/> | <img src="./docs/img/portal-wifi.jpg" alt="Configuración de red Wi-Fi" width="220"/> |
| Estado del sistema | Parámetros de automatización | Gestión de conectividad |

### Parámetros configurables

| Parámetro | Rango / opciones | Descripción |
|:---|:---|:---|
| Lámpara | ON / OFF | Lámpara principal, sin regulación de intensidad |
| Canal LED azul | 0–100 % | PWM, intervalos de 5 % |
| Canal LED rojo | 0–100 % | PWM, intervalos de 5 % |
| Fotoperiodo | Hora de encendido y apagado | Admite cruce de medianoche |
| Frecuencia de riego | Opciones predefinidas, hasta 168 horas | Intervalo en horas; 0 = desactivado |
| Duración de riego | 0–59 minutos | Al menos 1 minuto si está habilitado |
| Frecuencia de ventilación | Opciones predefinidas, hasta 168 horas | Intervalo en horas; 0 = desactivado |
| Duración de ventilación | 0–59 minutos | Al menos 1 minuto si está habilitado |
| Hora del dispositivo | Fecha y hora | Sincronización desde navegador y RTC |
| Interruptor general | ON / OFF | Habilitación global del sistema |
| Red Wi-Fi | SSID + contraseña | Configuración de conexión STA, prevista para nube y telemetría |

La programación utiliza un módulo RTC DS3231 para mantener la referencia temporal del dispositivo.

La especificación completa de las rutas HTTP, payloads, validaciones y respuestas se encuentra en [`docs/API-device.md`](docs/API-device.md).

---

## Hardware

El controlador utiliza un **ESP32-C3 Super Mini**, microcontrolador basado en arquitectura RISC-V con conectividad Wi-Fi integrada.

El dispositivo ejecuta la lógica de automatización, gestiona las salidas de control y aloja el servidor web utilizado para supervisar y configurar el sistema.

Adicionalmente, incorpora un módulo de reloj en tiempo real DS3231 y un buzzer para señalización sonora.

### Componentes y asignación de GPIO

| Componente | GPIO | Función |
|:---|:---:|:---|
| Lámpara | 0 | Salida digital, activa en LOW |
| LED azul | 1 | PWM, canal 1 |
| LED rojo | 2 | PWM, canal 2 |
| Buzzer | 3 | Señalización sonora, activo en LOW |
| Ventilador | 7 | Relé, activo en LOW |
| Bomba de agua | 10 | Relé, activo en LOW |
| RTC DS3231 | 8 / 9 | I²C: SDA / SCL, dirección 0x68 |
| Regulador AMS1117 | — | Regulación de alimentación a 3.3 V |

**Consideraciones de hardware:**

- Las salidas de control trabajan con lógica activa en bajo cuando se indica.
- Los actuadores de potencia requieren etapas de interfaz adecuadas; no deben conectarse directamente a los GPIO.
- La compatibilidad eléctrica de las lámparas, bombas y ventiladores debe verificarse antes de su instalación.
- La alimentación y las protecciones eléctricas deben dimensionarse de acuerdo con los actuadores utilizados.

La documentación completa, incluyendo esquemáticos, conexiones, etapas de potencia, alimentación y lista de materiales, se encuentra en [`docs/HARDWARE.md`](docs/HARDWARE.md).

<!-- Fotografía de PCB / prototipo ensamblado -->

---

## Arquitectura del sistema

El sistema se organiza en torno al ESP32-C3, que integra la interfaz de usuario, la API de comunicación y la lógica de control.

### Comunicación local

La comunicación entre el navegador y el microcontrolador se realiza mediante HTTP y JSON dentro de la red Wi-Fi generada por el dispositivo.

El portal utiliza una arquitectura de aplicación de página única (SPA), implementada en un único archivo HTML.

El firmware expone una API HTTP que recibe las solicitudes, valida los parámetros y aplica las configuraciones correspondientes.

### Gestión del firmware

El firmware gestiona:

- Inicialización y configuración de la red Wi-Fi.
- Servidor HTTP y API JSON.
- Autenticación y sesiones.
- Programación de tareas mediante RTC.
- Control de actuadores y canales PWM.
- Persistencia de configuración mediante NVS.
- Actualización OTA local.

### Backend

El proyecto contempla una arquitectura backend basada en FastAPI y PostgreSQL, orientada a ampliar las capacidades del sistema mediante autenticación, provisión y telemetría.

Esta infraestructura se desarrolla de manera independiente al controlador local, de modo que las funciones esenciales de automatización no dependan de su disponibilidad.

Los detalles de arquitectura y las decisiones de ingeniería se encuentran en [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## Estado del proyecto

SmartPlant se encuentra en desarrollo evolutivo. El firmware basado en Arduino-ESP32 constituye actualmente la implementación estable, mientras que la versión ESP-IDF se desarrolla en paralelo como migración.

### Estado general

| Funcionalidad | Estado |
|:---|:---|
| Portal web local | Implementado |
| API HTTP / JSON | Implementado |
| Automatización de iluminación | Implementado |
| Control PWM de canales LED | Implementado |
| Automatización de riego | Implementado |
| Automatización de ventilación | Implementado |
| Scheduling mediante RTC | Implementado |
| Gestión de sesiones | Implementado |
| Seguridad del portal (contraseña con hash, reset restringido al AP y límite de intentos de login) | Implementado |
| Wi-Fi AP+STA | Implementado |
| OTA local | Implementado, pendiente de probar en hardware |
| Backend: autenticación y provisión | Implementado |
| Telemetría | En desarrollo |
| Migración a ESP-IDF | En desarrollo |
| OTA segura mediante TLS | Planeado |
| Medición ambiental | Planeado |

> Los estados anteriores son un resumen orientativo. La evidencia y el nivel de verificación de cada capacidad se documentan individualmente en `docs/ROADMAP.md`.

### Próximas etapas

- Completar la migración del firmware a ESP-IDF.
- Incorporar telemetría y comunicación con el backend.
- Integrar mediciones de temperatura y humedad.
- Desarrollar actualizaciones OTA seguras mediante TLS.

El estado detallado, incluyendo las categorías *verificado*, *verificado en hardware*, *escrito sin probar*, *en curso* y *planeado*, se mantiene en [`docs/ROADMAP.md`](docs/ROADMAP.md).

---

## Estructura del repositorio

```text
.
├── ESP32_controller/   # Firmware estable (Arduino-ESP32)
├── firmware/           # Migración a ESP-IDF
├── HTML/               # Portal web, fuentes y scripts
├── ESP32_Board/        # Diseño de la tarjeta (en actualización)
├── pythonServer/       # Backend FastAPI + Alembic + Docker
├── docs/               # Documentación técnica
├── README.md
└── README.en.md
```

### Organización de los firmwares

El repositorio mantiene dos implementaciones del firmware:

**`ESP32_controller/` — Firmware estable**

Implementación basada en Arduino-ESP32, ubicada en la rama `main`. Es la versión funcional de referencia y la utilizada actualmente para flashear el dispositivo.

**`firmware/` — Migración a ESP-IDF**

Implementación en desarrollo, ubicada exclusivamente en la rama `esp-idf-migration`.

Esta versión utiliza el firmware estable como especificación de referencia y busca alcanzar paridad funcional antes de sustituirlo.

El portal web, backend, hardware y documentación son componentes compartidos. Los cambios realizados en estos directorios se integran entre ambas ramas mediante `git merge`.

La convención de ramas y el flujo de trabajo se describen en `docs/ARCHITECTURE.md` y `docs/ROADMAP.md`.

---

## Documentación

La documentación técnica está organizada en el directorio [`docs/`](docs/README.md).

| Documento | Contenido |
|:---|:---|
| [`ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Arquitectura general, decisiones de ingeniería y máquina de estados del portal. |
| [`FIRMWARE.md`](docs/FIRMWARE.md) | Arranque, scheduling, RTC, sesiones, Wi-Fi y OTA. |
| [`API-device.md`](docs/API-device.md) | Referencia de la API HTTP, rutas, payloads, validaciones y errores. |
| [`HARDWARE.md`](docs/HARDWARE.md) | Esquemáticos, pines, alimentación, conexiones, seguridad eléctrica y BOM. |
| [`BACKEND.md`](docs/BACKEND.md) | Arquitectura backend, modelo de datos y contratos de API. |
| [`ROADMAP.md`](docs/ROADMAP.md) | Estado verificable del proyecto y plan de migración. |
| [`pythonServer/README.md`](pythonServer/README.md) | Instrucciones para levantar el backend localmente. |

---

**SmartPlant v1.0**

*Controlador embebido y portal web local para sistemas de cultivo IoT.*
