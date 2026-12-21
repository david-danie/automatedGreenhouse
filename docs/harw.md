Hardware

Documentación del hardware de SmartPlant: arquitectura de la tarjeta de control, asignación de pines, alimentación, interfaces de actuadores, reloj de tiempo real, conexiones eléctricas, seguridad y lista de materiales.

1. Visión general
Responsabilidad y alcance

La tarjeta de control conecta el ESP32-C3 con los actuadores del sistema de cultivo. Se encarga de alimentar la electrónica de control, conmutar las salidas de iluminación, riego y ventilación, controlar los canales PWM opcionales y mantener la hora mediante un reloj de tiempo real (RTC).

La tarjeta no conmuta directamente las cargas de corriente alterna. Para ello utiliza relés o contactores externos, cuyas bobinas son accionadas mediante las etapas de salida de la tarjeta. Los contactos de estos dispositivos realizan la conmutación de las cargas de potencia.

Este documento describe el diseño electrónico de la tarjeta y sus interfaces externas. La selección definitiva de contactores, el dimensionamiento de las cargas y los diagramas de instalación se consideran parte de la implementación eléctrica de cada instalación.

Estado general: prototipo en desarrollo.

Bloque	Estado
Control de salidas digitales (optoacoplador y LED indicador)	Verificado en placa
Etapas de potencia de salidas digitales	Diseño, pendiente de montaje y validación
Buzzer	Diseño, pendiente de montaje y validación
Canales PWM azul y rojo	Diseño tentativo; falta definir la interfaz LED
RTC DS3231M	Diseño definido
Medición de temperatura (DS18B20)	Planeada, no implementada
Características principales
Controlador ESP32-C3: actualmente mediante una tarjeta Super Mini, con posibilidad de migración a un módulo WROOM.
Tres salidas digitales ON/OFF para iluminación, bomba y ventilación.
Aislamiento mediante optoacopladores en las salidas digitales.
Compatibilidad de diseño con bobinas externas de relés o contactores de 5, 12 o 24 VCD.
Dos canales PWM opcionales para controlar los espectros azul y rojo.
Buzzer activo de 5 V para señalización sonora.
Reloj de tiempo real DS3231M mediante interfaz I²C y alimentación de respaldo.
Alimentación de referencia de 24 VCD, con regulación a 5 V y posteriormente a 3.3 V.
Relación con el firmware y la arquitectura

La asignación de pines, la configuración PWM y las polaridades se definen en ESP32_controller/Constants.h.

El código constituye la referencia del comportamiento implementado. Las diferencias entre el diseño documentado y el firmware deben registrarse y resolverse antes de considerar una revisión como cerrada.

Documentación relacionada:

FIRMWARE.md: comportamiento del firmware.
API-device.md: interfaz HTTP del dispositivo.
ARCHITECTURE.md: arquitectura general y decisiones de diseño.
2. Arquitectura del hardware
2.1 Diagrama general
text
                       FUENTE PRINCIPAL 24 VCD
                                │
             ┌──────────────────┼───────────────────┐
             │                  │                   │
          Buck 24→5 V       Arreglos LED       Alimentación
             │              azul / rojo        de potencia
          Regulador              │              externa (+Vb)
           5→3.3 V               │                   │
             │                   │                   │
         ESP32-C3                │              Bobinas de
             │                   │              relés/contactores
       ┌─────┼──────┐            │                   │
       │     │      │            │                   │
      GPIO  PWM   I²C         MOSFET directo      MOSFET
       │     │      │            │                   │
       │     │    DS3231M     GND potencia       Optoacoplador
       │     │                                         │
       │     └── Canales azul/rojo                 GPIO digital
       │
       ├── Lámpara
       ├── Bomba
       ├── Ventilador
       └── Buzzer

     Contactos de relés/contactores externos
                    │
              Cargas de CA


El diagrama representa los bloques funcionales y no sustituye los esquemáticos eléctricos de cada etapa.

2.2 Organización por bloques
Bloque	Función	Sección
Controlador	ESP32-C3 y asignación de GPIO	3
Alimentación	Entrada de 24 V y regulación	4
Salidas digitales	Optoacopladores y MOSFET	5
Canales PWM	Control de LED azul y rojo	5
Buzzer	Señalización sonora	5
Reloj	DS3231M e interfaz I²C	6
PCB	Distribución y fabricación	7
Conexiones	Interfaces externas	8
Seguridad	Protecciones y aislamiento	9
2.3 Alimentación y dominios eléctricos

El diseño contempla tres dominios de alimentación:

Alimentación principal: 24 VCD para los arreglos LED y la entrada del convertidor buck.
Alimentación de control: 5 V y 3.3 V para la electrónica de la tarjeta.
Alimentación de potencia de actuadores: +Vb, correspondiente a la tensión de las bobinas externas de los relés o contactores.

La alimentación de las bobinas puede ser independiente de la fuente principal. Si se utiliza una fuente común, debe verificarse la configuración de tierras y las condiciones de aislamiento.

Los canales PWM utilizan MOSFET directamente conectados al dominio de potencia de los arreglos LED. Por tanto, no deben confundirse con las salidas digitales aisladas mediante optoacoplador.

3. Controlador principal
3.1 ESP32-C3

El controlador utiliza un microcontrolador ESP32-C3, basado en arquitectura RISC-V, con un núcleo de procesamiento y conectividad Wi-Fi integrada.

Actualmente se utiliza una tarjeta ESP32-C3 Super Mini. Se contempla una futura implementación mediante un módulo ESP32-C3 WROOM.

El microcontrolador opera con lógica de 3.3 V. Sus GPIO se utilizan exclusivamente como señales de control y no deben conectarse directamente a cargas que requieran una corriente superior a la admitida por sus especificaciones eléctricas.

3.2 Asignación de GPIO

La asignación se encuentra definida en ESP32_controller/Constants.h.

Componente	GPIO	Tipo	Función
Lámpara	0	Digital	Control ON/OFF
LED azul	1	PWM	Regulación de intensidad
LED rojo	2	PWM	Regulación de intensidad
Buzzer	3	Digital	Señalización sonora
Ventilador / extractor	7	Digital	Control ON/OFF
Bomba de agua	10	Digital	Control ON/OFF
I²C SDA	8	I²C	Datos del RTC
I²C SCL	9	I²C	Reloj del RTC

Imagen de referencia:

<div align="center">
<img src="./img/esp32-c3_connection.png" alt="Asignación de pines del ESP32-C3 Super Mini"/>
</div>

Las cuatro salidas digitales son activas en bajo:

LOW: salida activada.
HIGH: salida desactivada.

La polaridad se define mediante las constantes deviceOn y deviceOff de Constants.h. Los canales PWM tienen una lógica de control independiente.

3.3 Consideraciones eléctricas y de configuración
Estado durante el arranque

Durante el reset, los GPIO pueden permanecer temporalmente en alta impedancia. Las etapas de salida deben incorporar elementos de polarización que mantengan los actuadores desactivados durante este estado.

También debe verificarse el intervalo entre la configuración de un GPIO como salida y la primera escritura de su estado desactivado.

Este comportamiento todavía no se ha medido en la placa.

Pines de strapping

El diseño utiliza GPIO 2, 8 y 9, que participan en la configuración de arranque del ESP32-C3.

GPIO 2: utilizado para PWM rojo.
GPIO 8: utilizado como SDA.
GPIO 9: utilizado como SCL.

La presencia de resistencias externas, periféricos conectados y estados de las líneas durante el reset puede afectar el arranque.

Antes de cerrar el diseño deben verificarse las condiciones eléctricas de estos tres pines conforme a la documentación oficial de Espressif, particularmente los niveles de polarización y las combinaciones de estados admitidas.

En el caso del bus I²C, debe comprobarse que los dispositivos conectados no mantengan las líneas en estados incompatibles con el modo de arranque normal.

Si se presentan problemas de inicialización, se deberá evaluar la reasignación de las señales a GPIO que no intervengan en el strapping.

4. Alimentación
4.1 Entrada de alimentación

La referencia de diseño utiliza una fuente de alimentación de 24 VCD y 150 W.

La tensión de 24 V permite reducir la corriente necesaria para una misma potencia respecto a una alimentación de 12 V, disminuyendo las pérdidas resistivas en conductores y pistas.

La capacidad definitiva de la fuente debe dimensionarse considerando:

Potencia máxima de los arreglos LED.
Consumo del circuito de control.
Consumo de los actuadores alimentados desde la misma fuente.
Margen de funcionamiento y condiciones térmicas.

Como referencia, una carga total de 120 W requiere aproximadamente 5 A a 24 V. Una fuente de 150 W ofrece margen nominal respecto a esa demanda, siempre que sus condiciones de operación lo permitan.

Se contempla un LED indicador de presencia de alimentación de 24 V.

Pendiente: definir el conector de entrada, el fusible y la protección contra inversión de polaridad.

4.2 Regulación de voltaje

La regulación se realiza en dos etapas:

24 V → 5 V: convertidor buck MP1584 o equivalente.
5 V → 3.3 V: regulador AMS1117.

El uso de un convertidor buck evita las pérdidas térmicas excesivas que tendría un regulador lineal alimentado directamente desde 24 V.

El AMS1117 proporciona la alimentación de 3.3 V para la electrónica de control.

Debe verificarse su disipación térmica y capacidad de corriente considerando el consumo máximo del ESP32-C3, especialmente durante las transmisiones Wi-Fi.

También debe confirmarse la compatibilidad de la regulación externa con la alimentación de la tarjeta Super Mini o del futuro módulo WROOM, evitando alimentar simultáneamente entradas de alimentación incompatibles.

4.3 Distribución de alimentación
Riel	Elementos alimentados
24 V	Arreglos LED y convertidor buck
+Vb	Bobinas de relés o contactores externos
5 V	Buzzer y regulador de 3.3 V
3.3 V	ESP32-C3, DS3231M, pull-ups I²C, optoacopladores y circuitos de señalización

La alimentación de los LED indicadores debe dimensionarse individualmente de acuerdo con la tensión de su dominio.

4.4 Consumo y capacidad de corriente
Arreglos LED

Los canales PWM se dimensionan considerando el funcionamiento simultáneo de ambos canales al 100 %.

Como referencia inicial se contempla una potencia total de 60 a 120 W para una instalación pequeña de cultivo, con una distribución aproximada de potencia de 5:1 entre azul y rojo.

Un ejemplo de distribución de 120 W sería:

Canal	Potencia	Corriente aproximada a 24 V
Azul	100 W	4.17 A
Rojo	20 W	0.83 A
Total	120 W	5 A

Estos valores son referencias de dimensionamiento, no especificaciones definitivas de los arreglos LED.

La topología de control depende del tipo de iluminación seleccionado: arreglo de tensión constante o driver de corriente constante.

Otras cargas

Valores de referencia:

Bobinas de relé o contactor: menos de 200 mA como estimación inicial.
Buzzer: hasta 30 mA.
LED de optoacoplador: aproximadamente 6 mA.
LED indicadores: aproximadamente 2–3 mA, según su resistencia y tensión de alimentación.

Pendiente: medir el consumo del ESP32-C3 y el consumo total de la tarjeta.

4.5 Protecciones

El diseño contempla las siguientes protecciones:

Diodos flyback: instalados en antiparalelo con las bobinas de los relés o contactores para limitar los transitorios inductivos.
Protección de gate: diodo Zener de 10 V para limitar la tensión entre gate y source de los MOSFET de las salidas digitales.
Pull-down: resistencia de 100 kΩ para mantener apagados los MOSFET cuando no reciben señal de control.
Protección de contactos: posibilidad de incorporar redes snubber RC en las cargas inductivas de CA, de acuerdo con las especificaciones del relé y de la carga.
Aislamiento: optoacopladores entre los GPIO y las etapas de potencia de las salidas digitales.

Pendiente: definir y documentar la protección de entrada, incluyendo fusible, polaridad inversa y protección frente a sobretensiones