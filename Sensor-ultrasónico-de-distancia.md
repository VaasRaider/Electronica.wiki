# Sensor Ultrasónico de Distancia HC-SR04

El **HC-SR04** es un módulo sensor de distancia por ultrasonido ampliamente utilizado en robótica y automatización para la detección de obstáculos y la medición de proximidad sin contacto (Scherz & Monk, 2016). Su funcionamiento se basa en el principio de ecosonda (*sonar*): el módulo emite una ráfaga de ondas de alta frecuencia ($40\text{kHz}$) y calcula la distancia midiendo el intervalo de tiempo entre la emisión de la onda y la recepción de su eco reflejado en un objeto (ElecFreaks, 2013).

---

## 1. Principo de Funcionamiento y Especificaciones Técnicas

El sensor cuenta con dos transductores piezoeléctricos principales: un **transmisor (T)** que actúa como altavoz ultrasónico y un **receptor (R)** que actúa como micrófono (Scherz & Monk, 2016).

### Ecuación de Cálculo:

Sabiendo que la velocidad del sonido en el aire es de aproximadamente $343\text{ m/s}$ ($0.0343\text{ cm/}\mu\text{s}$) a $20^\circ\text{C}$, la distancia al objeto ($d$) se calcula dividiendo el tiempo total de ida y vuelta ($\Delta t$) entre dos:

$$d = \frac{\Delta t \times 0.0343\text{ cm/}\mu\text{s}}{2}$$

| Parámetro | Valor / Característica |
| --- | --- |
| **Voltaje de Operación** | $5\text{V DC}$ ($\pm 0.5\text{V}$) |
| **Consumo de Corriente** | ~$15\text{mA}$ en operación / < $2\text{mA}$ en reposo |
| **Rango de Medición** | $2\text{cm}$ a $400\text{cm}$ ($0.02\text{m} - 4\text{m}$) |
| **Precisión / Resolución** | $0.3\text{cm}$ ($3\text{mm}$) |
| **Ángulo de Eficiencia (Apertura)** | < $15^\circ$ |
| **Frecuencia de Ultrasonido** | $40\text{kHz}$ |
| **Señal de Disparo (Trigger)** | Pulso en alto de $10\mu\text{s}$ de duración mínima |
| **Señal de Salida (Echo)** | Pulso en alto en función del tiempo de vuelo ($150\mu\text{s} - 25\text{ms}$) |

---

## 2. Arquitectura y Mapeo de Pines

El módulo HC-SR04 consta de un conector header directo de 4 pines.

### Pines de Interfaz del Módulo:

* **VCC:** Alimentación $+5\text{V DC}$.
* **TRIG (Trigger):** Entrada digital de disparo. Recibe un pulso de $10\mu\text{s}$ generado por el microcontrolador para iniciar el disparo de ultrasonido.
* **ECHO (Eco):** Salida digital. Permanece en estado alto (`HIGH`) durante el tiempo que tarda la ráfaga ultrasónica en ir y regresar.
* **GND:** Tierra del sistema ($0\text{V}$).

---

## 3. Conexión de Hardware

### 3.1. Conexión con Arduino UNO

En Arduino UNO, al trabajar nativamente a $5\text{V}$, no se requieren componentes externos para acoplar las señales de $5\text{V}$ del sensor (Barrett, 2020).

```
  +------------------+             +--------------------+
  |   Arduino UNO    |             |   Módulo HC-SR04   |
  |                  |             |                    |
  |               5V |------------>| VCC                |
  |              GND |------------>| GND                |
  |          Pin D9  |------------>| TRIG               |
  |          Pin D8  |<-----------| ECHO               |
  +------------------+             +--------------------+

```

---

### 3.2. Conexión con ESP32 DevKit V1 (Modelo de 30 Pines)

El **ESP32** opera con lógica de $3.3\text{V}$ y requiere un tratamiento especial (Santos & Santos, 2019):

1. **Alimentación (VCC):** El HC-SR04 necesita $5\text{V}$ para emitir ondas con la intensidad requerida. Debe conectarse al pin **VIN / 5V** del ESP32.
2. **Entrada TRIG:** El pin TRIG tolera sin problemas la señal de $3.3\text{V}$ del ESP32 para iniciar la lectura.
3. **Protección del Pin ECHO:** El pin ECHO del sensor entrega un pulso de $5\text{V}$. Dado que los GPIO del ESP32 **no son tolerantes a $5\text{V}$**, es **imprescindible colocar un divisor de voltaje** (por ejemplo, resistencias de $1\text{k}\Omega$ y $2\text{k}\Omega$, o $10\text{k}\Omega$ y $20\text{k}\Omega$) entre el pin ECHO y el GPIO del ESP32 para reducir la tensión a ~$3.3\text{V}$ (Santos & Santos, 2019).

#### Tabla de Conexiones ESP32 (30 Pines) - HC-SR04:

| Pin HC-SR04 | Conexión | Pin ESP32 (30 Pines) | Descripción |
| --- | --- | --- | --- |
| **VCC** | Directa | **VIN / 5V** | Alimentación ($5\text{V}$) |
| **GND** | Directa | **GND** | Tierra común |
| **TRIG** | Directa | **GPIO 5** | Salida digital para pulso de disparo |
| **ECHO** | Vía Divisor de Tensión* | **GPIO 18** | Entrada digital para medir ancho de pulso |

**Divisor de tensión sugerido para ECHO: $R_1 = 1\text{k}\Omega$ entre ECHO y GPIO 18; $R_2 = 2\text{k}\Omega$ entre GPIO 18 y GND.*

```
  +------------------------+             +--------------------+
  |  ESP32 DevKit (30P)    |             |   Módulo HC-SR04   |
  |                        |             |                    |
  |             VIN / 5V   |------------>| VCC                |
  |             GND        |---+-------->| GND                |
  |                        |   |         |                    |
  |             GPIO 5     |------------>| TRIG               |
  |                        |   |         |                    |
  |                        |  [R2:2k]    |                    |
  |                        |   |         |                    |
  |             GPIO 18    |<--+--[R1:1k]--- ECHO             |
  +------------------------+             +--------------------+

```

---

## 4. Implementación en Software (Arduino IDE)

### 4.1. Código Completo de Lectura de Distancia (ESP32 / Arduino)

```cpp
/*☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄
☄                                                                            ☄
☄      ☘ DATOS GENERALES:                                                    ☄
☄      NOMBRE:      Lectura de distancia con sensor ultrasónico HC-SR04.     ☄
☄      FECHA:       16 de febrero de 2024.                                   ☄
☄      VERSIÓN:     1.0.                                                     ☄
☄                                                                            ☄
☄      AUTOR:       M. en C. Esli Castellanos Berján.                        ☄
☄      E-MAIL:      esli_castellanos@ucol.mx.                                ☄
☄      COMPAÑÍA:    Universidad de Colima - Facultad de Telemática.          ☄
☄                                                                            ☄
☄      uC:          ESP32-D0WD Dual Core / Arduino Compatible.               ☄
☄      Nombre:      ESP32-S / DevKit V1.                                     ☄
☄                                                                            ☄
☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄
☄                                                                            ☄
☄      ☘ DESCRIPCIÓN DEL PROGRAMA:                                           ☄
☄      Arquitectura de software para emitir el pulso de disparo (TRIG)       ☄
☄      y calcular el tiempo de retorno (ECHO) para determinar la distancia  ☄
☄      en centímetros (cm).                                                  ☄
☄      Voltaje de operación HC-SR04: 5V DC                                   ☄
☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄
☄                                                                            ☄
☄      ☘ NOTAS:                                                              ☄
☄      Velocidad del sonido considerada: 0.0343 cm/microsegundo.             ☄
☄      Recordar conectar divisor de voltaje en pin ECHO cuando se            ☄
☄      utilicen microcontroladores de 3.3V como el ESP32.                    ☄
☄                                                                            ☄
☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄*/

// Definición de pines para ESP32 (Ajustar si se usa Arduino UNO: TRIG = 9, ECHO = 8)
const uint8_t PIN_TRIG = 5;  /*~ Pin GPIO de salida para disparo ~*/
const uint8_t PIN_ECHO = 18; /*~ Pin GPIO de entrada para recepción de eco ~*/

// Constante para velocidad del sonido en cm/us
const float VELOCIDAD_SONIDO = 0.0343;

void setup ( void ) {
  Serial.begin ( 115200 );
  
  pinMode ( PIN_TRIG, OUTPUT );
  pinMode ( PIN_ECHO, INPUT );
  
  // Garantizar estado bajo inicial en el pin TRIG
  digitalWrite ( PIN_TRIG, LOW );
  delayMicroseconds ( 2 );
}

void loop ( void ) {
  // Generación del pulso de disparo de 10 microsegundos
  digitalWrite ( PIN_TRIG, HIGH );
  delayMicroseconds ( 10 );
  digitalWrite ( PIN_TRIG, LOW );
  
  // Medir el tiempo en microsegundos que el pin ECHO permanece en HIGH
  // Se establece un tiempo límite de espera (timeout) de 30000 us (~5 metros)
  unsigned long tiempoEcho = pulseIn ( PIN_ECHO, HIGH, 30000 );
  
  // Calcular la distancia en cm
  float distanciaCm = ( tiempoEcho * VELOCIDAD_SONIDO ) / 2.0;
  
  // Validación de rango
  if ( tiempoEcho == 0 || distanciaCm > 400.0 || distanciaCm < 2.0 ) {
    Serial.println ( "Fuera de rango o lectura inválida." );
  } else {
    Serial.print ( "Distancia: " );
    Serial.print ( distanciaCm, 2 );
    Serial.println ( " cm" );
  }
  
  delay ( 500 ); /*~ Muestreo cada 500 milisegundos ~*/
}

```

---

## 5. Diagnóstico y Solución de Problemas

1. **El sensor siempre devuelve valor $0$ o "Fuera de Rango":**
* **Falta de alimentación adecuada:** Verifica que el pin **VCC** del sensor esté conectado a la salida de **$5\text{V}$ (VIN)** y no a la de $3.3\text{V}$.
* **Cables invertidos:** Asegúrate de que los pines TRIG y ECHO no estén intercambiados en el programa.


2. **Lecturas erráticas o rebotes de señal:**
* **Superficies anguladas o absorbentes:** Si el objeto objetivo está inclinado en un ángulo superior a $15^\circ$, o está hecho de tela, esponja o materiales blandos, la onda ultrasónica se dispersa o se absorbe sin reflejarse de vuelta al receptor (Scherz & Monk, 2016).
* **Objetos muy cercanos (< 2cm):** El sensor tiene una "zona ciega" por debajo de los $2\text{cm}$.


3. **El ESP32 no responde o se bloquea:**
* **Ausencia de divisor de tensión:** Enviar impulsos de $5\text{V}$ directos desde el pin ECHO al ESP32 puede causar inestabilidad en el pin o dañar permanentemente el canal GPIO (Santos & Santos, 2019).



---

## Referencias

* Barrett, S. F. (2020). *Arduino Microcontroller Processing for Everyone!* (4th ed.). Morgan & Claypool Publishers. [https://doi.org/10.2200/S00985ED1V01Y202001DCS058](https://www.google.com/search?q=https://doi.org/10.2200/S00985ED1V01Y202001DCS058)
* ElecFreaks. (2013). *Ultrasonic Ranging Module HC-SR04 User Manual* (Data Sheet No. HC-SR04-V1.0). ElecFreaks Technology Co., Ltd. [https://www.elecfreaks.com/](https://www.elecfreaks.com/)
* Santos, R., & Santos, S. (2019). *ESP32 with HC-SR04 Ultrasonic Sensor with Arduino IDE*. Random Nerd Tutorials. [https://randomnerdtutorials.com/esp32-hc-sr04-ultrasonic-sensor/](https://www.google.com/search?q=https://randomnerdtutorials.com/esp32-hc-sr04-ultrasonic-sensor/)
* Scherz, P., & Monk, S. (2016). *Practical Electronics for Inventors* (4th ed.). McGraw-Hill Education.