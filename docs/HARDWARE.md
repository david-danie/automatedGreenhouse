# Hardware

Tarjeta de control del ESP32-C3: arquitectura, pines, alimentación, interfaces de actuadores, reloj, conexiones, seguridad eléctrica y lista de materiales.

## 1. Overview

### Responsabilidad y alcance

La tarjeta une el ESP32-C3 con los actuadores del cultivo. Alimenta la lógica a 3.3 V, conmuta la iluminación, la bomba de agua, el ventilador y el buzzer, y mantiene la hora con un reloj de tiempo real. La carga en CA no pasa por la tarjeta: la conmutan los contactos de relés o contactores externos, cuyas bobinas acciona la tarjeta.

Este documento cubre la tarjeta de control y su interfaz con la potencia. La selección de contactores y los diagramas de instalación se documentarán conforme avance la implementación en hardware.

**Estado:** prototipo.

| Parte | Estado |
|---|---|
| Lado de control de las salidas digitales (opto y LED indicador) | Verificado en la placa |
| Lado de potencia de las salidas digitales | Diseño, aún sin montar |
| Buzzer | Diseño recomendado, aún sin montar |
| Canales PWM azul y rojo | Tentativo: falta definir el tipo de arreglo LED |
| Medición de temperatura (DS18B20) | Planeada, aún no implementada en el firmware |

La medición de temperatura (DS18B20) es una labor preventiva: conocer el comportamiento de la temperatura del cultivo ayuda a anticipar problemas, y una versión futura podría además ejecutar acciones correctivas.

### Características principales

- ESP32-C3 con Wi-Fi integrado: una tarjeta Super Mini hoy y, más adelante, el módulo WROOM.
- Tres salidas digitales ON/OFF (lámpara, bomba y ventilador), aisladas con optoacoplador, que accionan bobinas de 5, 12 o 24 VCD.
- Dos canales PWM (1 kHz, 8 bits) para los espectros azul y rojo, opcionales.
- Buzzer activo de 5 V para la señalización sonora.
- Reloj de tiempo real DS3231 por I²C, con pila de respaldo.
- Fuente de 24 VCD como referencia de diseño, con regulación a 5 V y a 3.3 V.
- Todas las salidas ON/OFF son activas en bajo.

### Relación con firmware y arquitectura

- `ESP32_controller/Constants.h` es la fuente de verdad de pines, PWM y polaridad. Si la documentación y el código divergen, gana el código.
- El comportamiento del firmware está en [`FIRMWARE.md`](FIRMWARE.md); las rutas del dispositivo, en [`API-device.md`](API-device.md); el diseño del sistema y del portal, en [`ARCHITECTURE.md`](ARCHITECTURE.md).

## 2. Hardware architecture

### Diagrama general del hardware

```
                         Fuente 24 VCD  ──[680Ω]──▶|  LED "24 V"
          ┌──────────────────┼───────────────────────────┐
          │                  │                            │
      buck 24→5 V       arreglos LED (24 V)        bobinas relé/contactor
      → 3.3 V                azul / rojo             (5/12/24 VCD, +Vb externo)
          │                  ▲   ▲                         ▲   ▲   ▲
       ESP32-C3              │   │     GPIO 7,10,0 ─[opto]──┘   │   │  cada salida:
          │  PWM 1 kHz ──────┘   │       │  (aísla tierras)     │   │  flyback ∥ bobina
          │  (GPIO 1,2)          │       └── MOSFET (GND_potencia) ─┘  LED ind. en control
          └── MOSFET directo ────┘                    │
                                   contactos CA → motores ≤1 HP (120 VCA) + snubber RC

  GND_control (3.3 V)  ⟂  GND_potencia (+Vb)   — separadas (jumper opcional para unir)
```

### Organización por bloques funcionales

| Bloque | Función | Sección |
|---|---|---|
| Controlador | ESP32-C3 y asignación de pines | [3](#3-main-controller) |
| Alimentación | Fuente de 24 VCD, regulación a 5 V y a 3.3 V | [4](#4-power-supply) |
| Salidas digitales | Optoacoplador, MOSFET y bobina de relé o contactor (lámpara, bomba y ventilador) | [5](#5-actuator-interfaces) |
| Canales PWM | MOSFET directo a los arreglos LED azul y rojo | [5](#5-actuator-interfaces) |
| Buzzer | Buzzer activo con dos MOSFET | [5](#5-actuator-interfaces) |
| Reloj | DS3231 por I²C con pila de respaldo | [6](#6-timekeeping) |

### Flujo de alimentación y señales

- **Alimentación:** la fuente de 24 VCD alimenta los arreglos LED y, a través del buck, la lógica a 5 V y a 3.3 V. Las bobinas de los contactores toman un `+Vb` externo de 5, 12 o 24 VCD, según elija el usuario.
- **Señales de control:** cada GPIO digital excita el LED de un optoacoplador, que gobierna el MOSFET de la bobina. Los canales PWM manejan un MOSFET directo, sin opto, porque a 1 kHz un optoacoplador común deforma la señal.
- **Tierras:** `GND_control` (lógica a 3.3 V) y `GND_potencia` (`+Vb`) están separadas, con un jumper opcional para unirlas. Cerrarlo permite usar una sola fuente, pero anula el aislamiento galvánico.

## 3. Main controller

### ESP32-C3

Microcontrolador RISC-V de un núcleo a 160 MHz con Wi-Fi nativo, que sirve el portal completo desde su propia flash. Hoy se usa una tarjeta **ESP32-C3 Super Mini**; más adelante, el módulo **WROOM**. Opera a 3.3 V, y sus GPIO no manejan cargas directamente: todas las salidas pasan por una etapa de potencia.

### Asignación de GPIO

Definida en `ESP32_controller/Constants.h`.

| Componente | GPIO | Tipo | Notas |
|---|---|---|---|
| Lámpara | 0 | Digital | Control principal de iluminación, ON/OFF |
| LED azul | 1 | PWM canal 1 | 0–100 % desde el portal |
| LED rojo | 2 | PWM canal 2 | 0–100 % desde el portal |
| Buzzer | 3 | Digital | Señalización sonora no bloqueante |
| Ventilador / extractor | 7 | Contactor | ON/OFF |
| Bomba de agua | 10 | Contactor | ON/OFF |
| I²C SDA | 8 | I²C | Datos del bus (DS3231) |
| I²C SCL | 9 | I²C | Reloj del bus (DS3231) |

<div align="center">
  <img src="./img/esp32-c3_connection.png" alt="Conexión de pines del ESP32-C3 Super Mini"/>
</div>

Las cuatro salidas ON/OFF (lámpara, bomba, ventilador y buzzer) son **activas en bajo**: el GPIO en bajo enciende. La polaridad vive en las constantes `deviceOn` y `deviceOff` de `Constants.h`, y los canales PWM no dependen de ellas.

### Consideraciones eléctricas y de configuración

- **Estado inicial:** durante el reset y el arranque los GPIO están en alta impedancia, y los circuitos están pensados para quedar apagados en ese estado. Dentro de `begin()`, entre el `pinMode(OUTPUT)` de un pin y su primera escritura de `deviceOff`, el pin puede quedar un instante en bajo. No se ha medido.
- **Pines de strapping:** en el ESP32-C3 son los GPIO 2, 8 y 9, y el diseño usa los tres: el PWM rojo (GPIO 2) y el bus I²C (SDA en GPIO 8 y SCL en GPIO 9).
  - **GPIO 9** decide el arranque: en alto al reiniciar ejecuta el programa; en bajo entra al bootloader serie. Tiene un pull-up interno (~45 kΩ), y los pull-ups de 10 kΩ del bus I²C también lo mantienen en alto. Hay que comprobar que nada del bus lo fuerce a bajo durante el reset.
  - **GPIO 8** solo importa para entrar al bootloader. La combinación GPIO 8 = 0 y GPIO 9 = 0 es inválida.
  - **GPIO 2:** un pull-down de 100 kΩ (alta impedancia) no suele afectar el arranque, pero conviene verificarlo (ver "Strapping Pins" en el datasheet del ESP32-C3).
  - Si alguno da problemas de arranque, se reubica la señal a un GPIO sin strapping. Esto no se ha verificado en la placa; la descripción de GPIO 8 y 9 sale de la documentación de Espressif.

## 4. Power supply

### Entrada de alimentación

Fuente única de **24 VCD**, de 150 W (100 W si el tope de carga LED es 60 W), unos 125 % de la carga máxima. A 120 W, 24 V tira unos 5 A contra unos 10 A a 12 V: la mitad de corriente y una cuarta parte de las pérdidas I²R, con pistas y conectores más chicos. Un LED con resistencia de 680 Ω indica que la fuente está presente.

Pendiente de documentar: el conector de entrada.

### Regulación de voltaje

- **24 V → 5 V:** convertidor buck (MP1584 o equivalente). Un regulador lineal de 24 V a 3.3 V disiparía demasiado.
- **5 V → 3.3 V:** regulador AMS1117, que alimenta la lógica de la tarjeta.
- Opcional: un LED "3.3 V OK" tras el regulador (~2 mA).

### Distribución de alimentación

| Riel | Alimenta |
|---|---|
| 24 V | Arreglos LED (canales PWM) y el buck |
| `+Vb` (5, 12 o 24 V) | Bobinas de los relés o contactores. Es externo y lo elige el usuario; con 24 V puede ser la misma fuente |
| 5 V | Buzzer y el regulador de 3.3 V |
| 3.3 V | ESP32-C3, DS3231, pull-ups del bus I²C, LED de los optoacopladores, LED indicadores y el pull-up del buzzer |

Las tierras de control y de potencia se mantienen separadas (ver [Etapas de potencia y aislamiento](#etapas-de-potencia-y-aislamiento)).

### Consumo y capacidad de corriente

- **Arreglos LED:** se dimensionan al peor caso, cada canal al 100 %. La referencia de diseño es de 60 a 120 W para 1 a 2 m², con una relación 5:1 entre azul y rojo: el azul ronda los 100 W (~4.2 A a 24 V) y el rojo los 20 W (~0.85 A). Es solo una referencia: usar los canales PWM y con qué potencia queda a criterio del usuario.
- **Bobinas de relé o contactor:** menos de 0.2 A típico.
- **Buzzer:** 30 mA como máximo.
- **LED del opto:** unos 6 mA; **LED indicadores:** unos 2–3 mA a 3.3 V.

Pendiente de documentar: el consumo del ESP32-C3 y de la tarjeta completa.

### Protecciones

- **Flyback (1N4007)** en antiparalelo con cada bobina, para absorber el pico inductivo.
- **Zener de 10 V en el gate** del MOSFET de cada bobina, porque el AO3400A admite como máximo ±12 V entre gate y source.
- **Pull-down de 100 kΩ en el gate**, que lo mantiene apagado cuando el opto no conduce.
- **Snubber RC** en los contactos de CA.
- **Aislamiento galvánico** por optoacoplador entre control y potencia.

Pendiente de documentar: la protección de la entrada (fusible y polaridad inversa).

## 5. Actuator interfaces

### Iluminación principal

La lámpara es una salida digital (GPIO 0) con solo dos estados, encendida y apagada, y usa el mismo circuito que la bomba y el ventilador ([Etapas de potencia y aislamiento](#etapas-de-potencia-y-aislamiento)). Esto permite usar lámparas de cultivo comerciales que se manejen con un control ON/OFF simple, a través de un relé o contactor. No admite regulación de intensidad.

### Canales PWM azul y rojo

Son opcionales y están pensados para quien quiera controlar esos espectros con más precisión, adaptando la luz a la etapa del cultivo (más azul en vegetativo, más rojo en floración). Usan los GPIO 1 (azul) y 2 (rojo), con PWM a 1 kHz y 8 bits. El portal envía el valor como porcentaje (0–100 %) y el firmware lo escala con `map(valor, 0, 100, 0, 255)`, para que el contrato no dependa de la resolución del PWM.

Cada canal usa un MOSFET N lógico directo, sin opto (IRLZ44N o AOD4184), que conmuta desde 3.3 V. Aplica si el arreglo es de voltaje constante a 24 V:

<!-- TODO: reemplazar el diagrama ASCII de abajo por la captura del esquemático real.
     ![Canal PWM de LED](./img/pwm_led_sch.png)
     NOTA: sección aún no cerrada — el usuario podrá conectar sus propios LEDs/arreglos
     (punto de conexión flexible, como las bobinas). Capturar cuando se fijen límites
     de voltaje/corriente del canal. -->

```
            +24 V
              │
          [ ARREGLO LED ]        (azul o rojo)
              │
              │  Drain
 GPIO ──[100Ω]──┤ IRLZ44N / AOD4184 (N-ch, logic-level)
   │          │  Source
 [100k]       │
   │         GND
  GND
```

- Los 100 Ω protegen el pin y los 100 kΩ a GND mantienen el MOSFET apagado en el arranque.
- **Sin LED indicador:** el propio arreglo es el indicador visual, y un LED colgado del PWM parpadearía a 1 kHz, confuso como indicador de estado.
- **Pendiente de definir:** el tipo de arreglo, de voltaje constante o con driver de corriente constante. Con driver, el PWM no va a este MOSFET sino a la entrada de dimming del driver (PWM o 0–10 V), con otra topología. Mientras tanto, el MOSFET exacto del canal azul queda tentativo.

### Control de bomba de agua

El GPIO 10 acciona, a través de la salida digital descrita abajo, la bobina de un relé o contactor que conmuta la bomba o la electroválvula. Si es un motor de CA (hasta 1 HP a 120 VCA), los contactos llevan un snubber RC.

### Control de ventilación

El GPIO 7 acciona, con el mismo circuito, la bobina del relé o contactor de un ventilador o extractor.

### Buzzer

Buzzer **TMB12A05**: activo (oscilador integrado, suena con solo aplicarle DC), 5 V nominal, ≤ 30 mA, 2300 ± 300 Hz, ≥ 85 dB a 10 cm. Control ON/OFF desde el GPIO 3, activo en bajo (GPIO en bajo → suena).

<div align="center">
  <img src="./img/buzzer_output.png" alt="Esquemático del buzzer TMB12A05 con dos AO3400A (inversor e interruptor)"/>
</div>

El GPIO 3 maneja a Q4 (inversor) a través de R16 (100 Ω), y Q4 gobierna a Q5, que conmuta el lado bajo del buzzer. R17 (100 kΩ a +3.3 V) mantiene a Q4 conduciendo, y al buzzer callado, mientras el GPIO está en alta impedancia durante el reset y el arranque. D7 (1N4007, igual que en las salidas a relevador) absorbe el pico inductivo al apagar.

- **Dos etapas:** con un solo MOSFET N el buzzer sería activo en alto, y un P-MOSFET o PNP de lado alto no se apaga de forma fiable con un GPIO de 3.3 V contra 5 V (Vgs ≈ −1.7 V).
- **Alimentación a 5 V:** a 3.3 V queda por debajo del rango publicado (4–7 V). Va sin opto porque es parte del circuito de control.
- **Al energizar:** mientras el riel de 3.3 V no sube, el buzzer podría sonar unos milisegundos. No se ha medido.

**Vocabulario de pitidos.** El sonido comunica qué pasó, no solo "algo pasó", y los patrones se eligieron para que un error no se confunda con una confirmación. Los conteos están en `Constants.h` (`buzzerBeeps*`). Las conmutaciones rutinarias de riego, luz y ventilación y el polling de Wi-Fi no suenan, y el inicio de OTA tampoco, para no interferir con la escritura del primer bloque en flash.

| Evento | Patrón | Disparo | Bloqueante |
|---|---|---|---|
| Sistema listo (boot) | 1 corto | fin de `setup()` | No |
| Arranque sin RTC fiable | 4 cortos | fin de `setup()` si `!isRtcValid()` | No |
| Parámetros aplicados | 3 cortos (330/330) | `/newparams` → `STATUS_OK` | No |
| Login fallido o bloqueado | 2 cortos | `MISMATCH_CREDENTIALS` / `TOO_MANY_ATTEMPTS` | No |
| OTA correcta | 1 largo (~600 ms) | `/otaupdate` OK, antes del reinicio | Sí (reinicia) |
| OTA fallida | 2 cortos | error 401/403/500 de `/otaupdate` | Sí (breve) |
| Reset de fábrica | 1 largo (~600 ms) | `HARD_RESET`, antes del reinicio | Sí (reinicia) |

### Etapas de potencia y aislamiento

Cada salida digital (lámpara, bomba y ventilador, GPIO 0, 10 y 7) usa el mismo circuito, compatible con bobinas de 5, 12 o 24 VCD. Solo cambia el `+V_bobina` que el usuario alimente por el borne de potencia.

<div align="center">
  <img src="./img/relay_output.png" alt="Esquemático de una salida digital: opto PC817, MOSFET AO3400A y bobina de relé"/>
</div>

El optoacoplador PC817 separa el dominio de control (3.3 V, `GND_control`) del de potencia (`GND_potencia`). Con `GPIO = 0` circula corriente por el LED del opto (pines 1-2) y por el LED indicador. El fototransistor (pines 3-4) trabaja como **seguidor de emisor**: sube el gate del MOSFET a través de 10 kΩ y la bobina se energiza. Con `GPIO = 1`, el pull-down de 100 kΩ descarga el gate y la bobina se apaga. La señal no se invierte.

- **Activo en bajo:** con el GPIO en alta impedancia (reset y arranque), el cátodo del opto queda flotando, no circula corriente y la salida se apaga sola, sin necesitar pull-down. Coincide con `deviceOn = LOW` del firmware.
- **Tierras separadas:** por defecto `GND_control` y `GND_potencia` no se unen y el aislamiento es real. Un jumper opcional permite usar una sola fuente (p. ej. 5 V para control y bobinas), pero al cerrarlo se pierde el aislamiento galvánico.
- **LED indicador:** va en el lado de control, en sumidero igual que el opto, con una resistencia fija de 680 Ω que no depende del voltaje de la bobina. Indica lo que pide el firmware, no que la bobina reciba corriente. Opcional: un LED "+Vb" en el lado de potencia (680 Ω, 2.2 kΩ o 4.7 kΩ para 5, 12 o 24 V).

## 6. Timekeeping

### RTC DS3231

Para temporizar el encendido y apagado de los equipos se usa un **DS3231** por I²C (dirección `0x68`), compensado por temperatura y de baja deriva. Va montado directamente en la tarjeta como IC de 8 pines (DS3231M), no como módulo. La hora no se configura con botones: el navegador la sincroniza en cada `POST /newparams` ([`FIRMWARE.md`](FIRMWARE.md#5-time-management)).

### Comunicación I²C

El bus usa el GPIO 8 (SDA) y el GPIO 9 (SCL), con pull-ups de 10 kΩ a 3.3 V. El firmware lee el RTC una vez por segundo, y es el único punto de I²C periódico. Los GPIO 8 y 9 son pines de strapping; ver [Consideraciones eléctricas y de configuración](#consideraciones-eléctricas-y-de-configuración).

<table align="center">
  <tr>
    <th>Diagrama típico de conexión.</th>
    <th>Diagrama de conexión final.</th>
  </tr>
  <tr>
    <th><img src="./img/ds3231_wiri.png" alt="Diagrama típico RTC"/></th>
    <th><img src="./img/ds3231_conecction.png" alt="Diagrama de conexión final del RTC"/></th>
  </tr>
</table>

### Alimentación de respaldo

El DS3231 se alimenta a 3.3 V, y el pin VBAT toma una pila CR2032 que mantiene la hora sin alimentación. Un DS3231 sin pila arranca en `2000-01-01 00:00:00`.

### Precisión y consideraciones

- El chip levanta el bit OSF cuando el oscilador se detuvo (primer arranque, pila agotada o pérdida total de alimentación). El firmware lo usa para saber que la hora no es fiable y, mientras tanto, no acciona ningún actuador ([`FIRMWARE.md` § Validación del reloj](FIRMWARE.md#validación-del-reloj)).
- Pendiente de documentar: la precisión del reloj y la vida esperada de la pila.

## 7. PCB design

### Diseño esquemático

Los esquemáticos vigentes son los de este documento: entrada de GPIO ([sección 3](#asignación-de-gpio)), salida digital y buzzer ([sección 5](#5-actuator-interfaces)) y RTC ([sección 6](#6-timekeeping)).

### Diseño de PCB

Pendiente de documentar. Los archivos de `ESP32_Board/` (KiCad) no corresponden todavía al diseño actual: el esquemático es de una versión anterior (con un ESP32-S3-WROOM-1U) y el archivo `.kicad_pcb` está vacío.

### Distribución de componentes

Pendiente de documentar.

### Consideraciones de fabricación

- Los componentes se eligieron entre los comunes (Basic) de JLCPCB.
- Las tierras `GND_control` y `GND_potencia` no se unen en el PCB; el jumper opcional (solder-bridge) permite unirlas.

## 8. Electrical connections

### Conectores

Pendiente de documentar. Lo que sí está definido es que la tarjeta tiene un borne de potencia para el `+V_bobina` y una conexión de bobina por cada salida digital.

### Diagramas de conexión

Los diagramas de conexión de cada bloque están en las secciones [3](#asignación-de-gpio) (pines), [5](#5-actuator-interfaces) (salidas digitales y buzzer) y [6](#6-timekeeping) (RTC).

### Interfaces externas

- **Wi-Fi:** el ESP32-C3 aprovecha su Wi-Fi integrado en modo AP+STA ([`FIRMWARE.md` § Modo AP+STA](FIRMWARE.md#modo-apsta)).
- **Alimentación y potencia:** la fuente de 24 VCD, el `+V_bobina` y los contactos del relé o contactor (ver las secciones 4 y 5).

<div align="center"><img src="./img/wirelessI.png" alt="Interfaz inalámbrica"/></div>

### Ejemplos de instalación

Instalación propuesta para la conexión de los actuadores al gabinete de control. Las salidas del microcontrolador no accionan las cargas directamente: pasan por la etapa de potencia (MOSFET lógico) y de ahí a las bobinas de los contactores, que son los que conmutan la potencia en CA.

<div align="center"><img src="./img/gabinete1.jpg" alt="Gabinete eléctrico" width="425" height="516"/></div>

La selección de contactores, los diagramas eléctricos y la conexión final se documentarán conforme avance la implementación en hardware.

## 9. Electrical safety

### Separación de baja y alta tensión

El optoacoplador traslada la señal del GPIO al lado de potencia sin unir las tierras. Los contactos del relé o contactor están aislados de la bobina. Cerrar el jumper de tierras anula el aislamiento galvánico entre control y potencia.

### Protección de cargas inductivas

- **Bobina:** el flyback (1N4007) en antiparalelo absorbe el pico al cortar, y protege el MOSFET. Es obligatorio y igual para 5, 12 y 24 V.
- **Contactos de CA:** un snubber RC (100 Ω 2 W más 0.1 µF X2 275 VCA, en serie) en paralelo con los contactos o la carga protege del arco al abrir un motor inductivo de hasta 1 HP a 120 VCA, y reduce la EMI.

### Consideraciones de instalación

El relé o contactor es a criterio del usuario. Si conmuta un motor de CA, sus contactos deben dimensionarse para ese inrush (categoría AC-3) y la bobina define el `+V_bobina` (5, 12 o 24 VCD). Pendiente de confirmar: que se consigan contactores con bobina de 24 VCD y su consumo (corriente de retención y pico de arranque).

### Limitaciones de diseño

- El lado de potencia de las salidas digitales, el buzzer y los canales PWM están en una etapa de diseño; ver el estado en la [sección 1](#responsabilidad-y-alcance).
- Con el jumper de tierras cerrado, no hay aislamiento galvánico.
- Quien conozca la contraseña del AP puede restablecer el equipo sin credenciales (ver [`FIRMWARE.md`](FIRMWARE.md#nuevo-cultivo-y-factory-reset)). Endurecerlo requeriría hardware, como un botón físico.

## 10. Bill of materials (BOM)

### Lista de componentes

| Función | Componente | Alternativa |
|---|---|---|
| Controlador | ESP32-C3 Super Mini | Módulo WROOM (más adelante) |
| Reloj de tiempo real | DS3231M (IC de 8 pines), con pila CR2032 | — |
| Regulador de 3.3 V | AMS1117 | — |
| Convertidor 24 V → 5 V | Buck MP1584 | Equivalente |
| Optoacoplador (salidas digitales) | PC817 (DIP-4 o SOP-4) | — |
| MOSFET de bobina de contactor y del buzzer | AO3400A (SOT-23) | — |
| MOSFET de canal PWM (azul y rojo) | IRLZ44N (TO-220) | AOD4184 (DPAK, SMD) |
| Zener de protección del gate | MM3Z10VT1G (10 V) | — |
| Diodo flyback (bobinas y buzzer) | 1N4007 | — |
| Snubber RC (contactos de CA) | 100 Ω ≥ 2 W más 0.1 µF X2 275 VCA, en serie | — |
| Buzzer | TMB12A05 | — |
| LED indicador de salida | LED más 680 Ω | — |
| LED indicador de sistema | LED más 680 Ω ("24 V presente" y, opcional, "3.3 V OK") | — |
| Fuente | 24 VCD, 150 W | 100 W si el tope de la carga LED es 60 W |

Pendiente de documentar: cantidades y referencias de fabricante (LCSC) completas.

### Características y especificaciones

- **AO3400A:** 30 V y ~5.7 A. Su Vgs máximo es ±12 V (de ahí el Zener del gate), con RDS(on) especificada a 4.5 V. Con bobina de 5 V el gate queda en ≈ 4.4 V (divisor 10 kΩ / 100 kΩ). A 24 V y a 3.3 V de gate, su RDS(on) sube y queda justo, así que solo sirve para cargas pequeñas.
- **PC817:** VCEO de 35 V, con margen a 24 V. El LED del opto circula unos 6 mA, con 330 Ω y `(3.3 − 1.2) / 330`. El fototransistor trabaja como seguidor de emisor (`colector → +V_bobina`, `emisor → 10 kΩ → gate`).
- **Zener (10 V):** cátodo al gate, ánodo a `GND_potencia`. Con bobinas de 12 o 24 V limita Vgs a ~10 V, y el 10 kΩ en serie limita su corriente (~1.4 mA a 24 V). A 5 V no actúa.
- **IRLZ44N / AOD4184:** *logic-level*, con margen de tensión y de RDS(on) para el canal azul (~4.2 A a 24 V).
- **TMB12A05:** 2300 ± 300 Hz, ≤ 30 mA, ≥ 85 dB a 10 cm, 4–7 V.

### Alternativas compatibles

Están en la última columna de la [lista de componentes](#lista-de-componentes). Pendiente de documentar: otras alternativas validadas.

## 11. Assembly and validation

### Ensamblaje

Pendiente de documentar.

### Verificaciones eléctricas

Verificado en la placa: el lado de control de las salidas digitales (el LED indicador enciende con el GPIO en bajo). Por medir al montar:

- Vgs del MOSFET del lado de potencia, con cada bobina (5, 12 y 24 V).
- Nivel de los GPIO entre `pinMode(OUTPUT)` y la primera escritura de `deviceOff`.
- Que el buzzer no suene al energizar, con el riel de 5 V arriba y el de 3.3 V aún sin subir.
- Arranque con los pines de strapping (GPIO 2, 8 y 9), en particular que nada del bus I²C fuerce el GPIO 9 a bajo.

### Pruebas de funcionamiento

No hay test runner: la validación se hace en hardware o a mano. El pitido de arranque confirma que el buzzer funciona y que el RTC dio una hora fiable (ver el vocabulario de pitidos en la sección 5). Los pasos de prueba del firmware están en [`FIRMWARE.md` § Compilación y flasheo](FIRMWARE.md#compilación-y-flasheo).

### Diagnóstico de fallas

- **El equipo "no hace nada":** la causa más probable es el modo seguro del RTC (hora no fiable, por ejemplo con la pila agotada). El portal lo muestra como "En espera". Se resuelve cambiando la pila y guardando parámetros ([`FIRMWARE.md` § Modo seguro y recuperación](FIRMWARE.md#modo-seguro-y-recuperación)).
- **Arranque de 4 pitidos:** el RTC no entregó una hora fiable.
- **Un relé o LED con brillo débil que no conmuta bien:** el síntoma típico de un pin que quedó como entrada flotante en lugar de salida firme, por inicializarlo antes de que el framework terminara de preparar los periféricos.
- **El LED indicador enciende pero el actuador no:** el problema está en el lado de potencia (opto, MOSFET, bobina o `+V_bobina`), que aún no está montado ni verificado.

## 12. Hardware revisions

### Revisiones de PCB

Pendiente de documentar.

### Cambios de componentes

- **Salidas digitales:** el relé de estado sólido SSR AQH2213 de la primera iteración se sustituyó por un optoacoplador PC817, un MOSFET lógico y un relé o contactor con bobina de CD.
- **Polaridad:** desde la versión 1.0.1 del firmware, las cuatro salidas ON/OFF son activas en bajo (antes eran activas en alto), con el opto en sumidero.
- **Buzzer:** diseño con el TMB12A05 y dos AO3400A (inversor e interruptor).
- **Fuente y regulación:** fuente única de 24 VCD con buck a 5 V y regulador a 3.3 V, en lugar de un regulador lineal desde 24 V.

### Historial de modificaciones

Pendiente de documentar: las fechas y versiones de cada cambio.
