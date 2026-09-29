# Módulo Buzzer (Zumbador) Activo y Pasivo

Un **buzzer** o zumbador es un transductor electroacústico que convierte señales eléctricas en ondas sonoras (Platt, 2012). Basados principalmente en tecnología piezoeléctrica o electromagnética, son componentes fundamentales para la retroalimentación auditiva en sistemas embebidos, alarmas, temporizadores y dispositivos de interfaz hombre-máquina (HMI) (Scherz & Monk, 2016).

Existen dos variantes principales de buzzers según la arquitectura de sus componentes internos: **buzzers activos** y **buzzers pasivos**. Comprender sus diferencias es clave para elegir el componente adecuado según la complejidad del proyecto.

---

## 1. Especificaciones Técnicas y Comparativa

La diferencia fundamental radica en la presencia o ausencia de un **oscilador interno** dentro de la cápsula del componente (Platt, 2012).

| Parámetro / Característica | Buzzer Activo | Buzzer Pasivo |
| --- | --- | --- |
| **Oscilador Interno** | **Sí** integrado | **No** (requiere señal externa) |
| **Señal de Entrada** | Tensión continua DC ($3.3\text{V} - 5\text{V}$) | Señal de onda cuadrada / PWM |
| **Control de Frecuencia** | Fija (Tono único por defecto) | Variable (Permite notas y melodías) |
| **Identificación Física** | Fondo sellado con resina/etiqueta verde | Placa PCB o verde expuesta |
| **Consumo de Corriente** | ~20mA - 30mA | ~10mA - 20mA
| **Tensión de Operación** | $3.3\text{V} - 5\text{V DC}$ | $3.3\text{V} - 5\text{V Peak-to-Peak}$ |
| **Uso Principal** | Alarmas simples, beeps de confirmación | Generación de melodías, tonos ajustables |

---

## 2. Arquitectura y Mapeo de Pines

Los buzzers pueden encontrarse en formato componente individual (2 pines) o integrados en módulos breakout PCB de 3 pines (como los módulos KY-012 activo y KY-006 pasivo) (McRoberts, 2013).

```
   Módulo PCB (3 Pines)                Buzzer Componente (2 Pines)
   +-------------------+                   +-----------------+
   |  [ ] S   (Señal)  |                   |    (+) Anodo    |
   |  [ ] VCC (+5V/3.3)|                   |    (-) Cátodo   |
   |  [ ] -   (GND)    |                   +-----------------+
   +-------------------+

```

### Pines de Interfaz del Módulo (3 Pines):

* **S / OUT / I (Señal):** Recibe la orden digital (HIGH/LOW) para un buzzer activo, o la señal de frecuencia PWM para un buzzer pasivo.
* **VCC / (+):** Alimentación ($+3.3\text{V}$ a $+5\text{V}$). *(En algunos módulos de 3 pines, este pin viene deshabilitado o sin conectar internamente)*.
* **GND / (-):** Tierra del sistema ($0\text{V}$).

---

## 3. Conexión de Hardware

Debido al consumo de corriente de un piezoeléctrico, en salidas digitales de microcontroladores se puede conectar directamente para tonos breves o usar un transistor NPN (como el 2N2222) para proteger el pin de E/S ante cargas prolongadas (Monk, 2016).

### 3.1. Conexión con Arduino UNO

En Arduino UNO, las salidas digitales ($5\text{V}$) pueden controlar directamente ambos tipos de buzzers.

```
  +------------------+             +--------------------+
  |   Arduino UNO    |             |   Módulo Buzzer    |
  |                  |             |   Activo / Pasivo  |
  |               5V |------------>| VCC                |
  |              GND |------------>| GND (-)            |
  |          Pin D8  |------------>| S (Señal)          |
  +------------------+             +--------------------+

```

---

### 3.2. Conexión con ESP32 DevKit V1 (Modelo de 30 Pines)

El **ESP32** funciona con lógica de $3.3\text{V}$ (Espressif Systems, 2022). Aunque puede accionar la mayoría de los módulos de buzzer con $3.3\text{V}$, conectar el VCC a la línea de **VIN / 5V** incrementa sustancialmente la potencia del volumen producido por la cavidad de resonancia (Scherz & Monk, 2016).

#### Tabla de Conexiones ESP32 (30 Pines) - Módulo Buzzer:

| Pin Buzzer | Pin ESP32 (30 Pines) | Descripción |
| --- | --- | --- |
| **GND (-)** | **GND** | Tierra común |
| **VCC (+)** | **VIN / 5V** o **3.3V** | Alimentación principal |
| **S (Señal)** | **GPIO 4** (o GPIO 25) | Pin digital / Salida PWM |

```
  +------------------------+             +--------------------+
  |  ESP32 DevKit (30P)    |             |   Módulo Buzzer    |
  |                        |             |                    |
  |             VIN / 5V   |------------>| VCC                |
  |             GND        |------------>| GND (-)            |
  |             GPIO 4     |------------>| S (Señal)          |
  +------------------------+             +--------------------+

```

---

## 4. Implementación en Software (Arduino IDE)

### 4.1. Código para Buzzer Activo (Generación de Alarmas y Pulsos)

Un **buzzer activo** solo requiere una señal digital estándar (`HIGH` para sonar, `LOW` para silenciar). No se debe utilizar la función `tone()` en un buzzer activo, ya que no modificará la frecuencia del tono interno (Platt, 2012).

```cpp
/*☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄
☄      ☘ PROGRAMA: Control de Buzzer Activo                          ☄
☄      DESCRIPCIÓN: Genera impulsos sonoros periódicos (Beep-Beep)     ☄
☄      COMPATIBILIDAD: Arduino UNO / ESP32 DevKit V1                 ☄
☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄*/

const int BUZZER_PIN = 4; // GPIO 4 en ESP32 (o Pin 8 en Arduino UNO)

void setup() {
  pinMode(BUZZER_PIN, OUTPUT);
}

void loop() {
  // Generar un Beep de advertencia
  digitalWrite(BUZZER_PIN, HIGH); // Encender buzzer activo
  delay(100);                     // Mantener por 100 ms
  digitalWrite(BUZZER_PIN, LOW);  // Apagar buzzer
  delay(100);                     // Pausa de 100 ms

  digitalWrite(BUZZER_PIN, HIGH); 
  delay(100);
  digitalWrite(BUZZER_PIN, LOW);
  
  delay(2000);                    // Esperar 2 segundos antes del siguiente ciclo
}

```

---

### 4.2. Código para Buzzer Pasivo (Melodías y Escala Musical)

Un **buzzer pasivo** requiere oscilaciones continuas para generar sonidos. En la plataforma Arduino IDE, la función universal `tone(pin, frecuencia, duración)` es totalmente compatible tanto para microcontroladores AVR (Arduino) como para el núcleo oficial de ESP32 (versiones modernas del ESP32 Core) (Arduino Foundation, 2023).

```cpp
/*☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄
☄      ☘ PROGRAMA: Control de Buzzer Pasivo                          ☄
☄      DESCRIPCIÓN: Reproducción de una escala musical básica        ☄
☄      COMPATIBILIDAD: Arduino UNO / ESP32 DevKit V1                 ☄
☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄*/

#include <Arduino.h>

const int BUZZER_PASIVO_PIN = 4; // GPIO 4 en ESP32 (o Pin 8 en Arduino)

// Definición de frecuencias de notas musicales en Hertz (Hz)
#define NOTE_C4  262 // Do
#define NOTE_D4  294 // Re
#define NOTE_E4  330 // Mi
#define NOTE_F4  349 // Fa
#define NOTE_G4  392 // Sol
#define NOTE_A4  440 // La
#define NOTE_B4  494 // Si
#define NOTE_C5  523 // Do (Siguiente octava)

// Arreglo con la secuencia de notas
int melodia[] = {
  NOTE_C4, NOTE_D4, NOTE_E4, NOTE_F4, NOTE_G4, NOTE_A4, NOTE_B4, NOTE_C5
};

// Duración de cada nota en milisegundos
int duracionNota = 250; 

void setup() {
  pinMode(BUZZER_PASIVO_PIN, OUTPUT);
}

void loop() {
  // Recorrer las 8 notas musicales
  for (int i = 0; i < 8; i++) {
    // tone(pin, frecuencia, duracion_ms)
    tone(BUZZER_PASIVO_PIN, melodia[i], duracionNota);
    
    // Pausa entre notas para distinguirlas claramente
    delay(duracionNota * 1.30);
  }

  noTone(BUZZER_PASIVO_PIN); // Detener generación de sonido
  delay(3000);               // Pausa de 3 segundos antes de repetir
}

```

---

## 5. Diagnóstico y Solución de Problemas

1. **El buzzer pasivo solo emite un "click" metálico al encender y se apaga:**
* **Causa:** Se está utilizando `digitalWrite(pin, HIGH)` en un buzzer pasivo en lugar de una señal de frecuencia como `tone()`.


2. **El buzzer activo produce un chirrido extraño o no genera un tono limpio:**
* **Causa:** Se está enviando una señal PWM o `tone()` a un buzzer activo. Cambia la lógica de programación a `digitalWrite(pin, HIGH / LOW)`.


3. **El sonido es sumamente tenue / casi imperceptible:**
* **Causa:** El voltaje suministrado ($3.3\text{V}$) no es suficiente para excitar la lámina piezoeléctrica. Conecta el pin **VCC** del módulo a la línea de **$5\text{V}$ (VIN)** del microcontrolador.


4. **El microcontrolador se reinicia al sonar el buzzer:**
* **Causa:** Consumo pico de corriente o ruido inductivo/capacitivo de retorno. Coloca una resistencia en serie de $100\Omega$ entre el GPIO y la señal del buzzer o alimenta el buzzer mediante un transistor NPN (2N2222) (McRoberts, 2013).



---

## Referencias

* Arduino Foundation. (2023). *Tone Function Reference*. Arduino Documentation. [https://docs.arduino.cc/language-functions/advanced-io/tone/](https://docs.arduino.cc/language-functions/advanced-io/tone/)
* Espressif Systems. (2022). *ESP32 Series Datasheet* (Version 4.1). Espressif Documentation. [https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf)
* McRoberts, M. (2013). *Beginning Arduino* (2nd ed.). Apress. [https://doi.org/10.1007/978-1-4302-5017-3](https://doi.org/10.1007/978-1-4302-5017-3)
* Monk, S. (2016). *Programming Arduino: Getting Started with Sketches* (2nd ed.). McGraw-Hill Education.
* Platt, C. (2012). *Make: Electronics: Learning Through Discovery*. O'Reilly Media.
* Scherz, P., & Monk, S. (2016). *Practical Electronics for Inventors* (4th ed.). McGraw-Hill Education.