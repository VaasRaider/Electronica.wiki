# Módulo Pantalla LCD 16x2 con Adaptador I2C (PCF8574)

La pantalla de cristal líquido (LCD) de 16x2 caracteres basada en el controlador estándar Hitachi HD44780 es uno de los dispositivos de visualización más utilizados en proyectos de electrónica y sistemas embebidos (Barrett, 2020). Originalmente, este módulo requiere al menos 6 pines de E/S digitales para comunicarse con un microcontrolador en modo de 4 bits (además de los pines de alimentación y contraste).

Para optimizar el uso de pines, se integra en la parte posterior el módulo **I2C Backpack**, el cual utiliza el circuito integrado **PCF8574**. Este integrado actúa como un expansor de puertos de 8 bits gestionado mediante el protocolo de comunicación serial I2C, reduciendo la interfaz a únicamente 2 líneas lógicas de datos/reloj (SDA y SCL) y 2 de alimentación (Monk, 2016).

---

## 1. Especificaciones Técnicas

| Parámetro | Valor / Característica |
| --- | --- |
| **Matriz de caracteres** | 16 columnas x 2 filas (32 caracteres totales) |
| **Controlador de pantalla** | Hitachi HD44780 o equivalente |
| **Expansor I2C** | PCF8574T o PCF8574AT (Texas Instruments, 2015) |
| **Voltaje de Operación (LCD)** | $5\text{V DC}$ ($\pm 0.5\text{V}$) |
| **Nivel Lógico de Señales (SDA/SCL)** | Compatible con $5\text{V}$ (Arduino) y $3.3\text{V}$ (ESP32) |
| **Dirección I2C por defecto** | `0x27` (PCF8574T) o `0x3F` (PCF8574AT) |
| **Ajuste de contraste** | Potenciómetro trimpot integrado en la placa posterior |
| **Retroiluminación (Backlight)** | LED Azul o Verde/Amarillo (con jumper de habilitación) |
| **Consumo de corriente** | ~$1.5\text{mA}$ (sin LED) / ~$120\text{mA}$ (con LED encendido) |

---

## 2. Arquitectura y Mapeo de Pines

El módulo I2C Backpack se solda directamente a los 16 pines del conector del LCD 16x2. Las conexiones entre el expansor PCF8574 y el LCD están predefinidas internamente en la placa de circuito impreso.

### Pines de Interfaz del Módulo:

* **GND:** Tierra del sistema ($0\text{V}$).
* **VCC:** Alimentación ($+5\text{V}$).
* **SDA (Serial Data):** Línea de datos bidireccional I2C.
* **SCL (Serial Clock):** Línea de señal de reloj I2C.

---

## 3. Conexión de Hardware

El protocolo I2C utiliza pines dedicados en cada plataforma de desarrollo hardware. A continuación se detallan los esquemas para **Arduino UNO** y **ESP32 DevKit V1 (30 pines)**.

### 3.1. Conexión con Arduino UNO

En un Arduino UNO, las líneas SDA y SCL corresponden a los pines analógicos A4 y A5 respectivamente.

```
  +------------------+             +--------------------+
  |   Arduino UNO    |             |  LCD 16x2 + I2C    |
  |                  |             |                    |
  |               5V |------------>| VCC                |
  |              GND |------------>| GND                |
  |        A4 (SDA)  |------------>| SDA                |
  |        A5 (SCL)  |------------>| SCL                |
  +------------------+             +--------------------+

```

---

### 3.2. Conexión con ESP32 DevKit V1 (Modelo de 30 Pines)

El microcontrolador **ESP32** (Espressif Systems, 2022) opera con lógica de $3.3\text{V}$. Sin embargo, el módulo LCD requiere $5\text{V}$ para que la pantalla y la retroiluminación funcionen con el contraste adecuado (Santos & Santos, 2019). Por este motivo, el pin **VCC** del LCD debe conectarse al pin **VIN / 5V** del ESP32 (el cual entrega $5\text{V}$ provenientes del puerto USB).

Las líneas de comunicación I2C por defecto en la variante de 30 pines corresponden a **GPIO 21 (SDA)** y **GPIO 22 (SCL)**. El circuito integrado PCF8574 reconoce los niveles lógicos de $3.3\text{V}$ generados por el ESP32 en estas líneas sin necesidad de convertidor de niveles (Santos & Santos, 2019).

#### Tabla de Conexiones ESP32 (30 Pines) - LCD I2C:

| Pin LCD I2C | Pin ESP32 (30 Pines) | Descripción |
| --- | --- | --- |
| **GND** | **GND** | Tierra común |
| **VCC** | **VIN / 5V** | Alimentación principal ($5\text{V}$ desde USB) |
| **SDA** | **GPIO 21** | Línea de datos I2C por defecto |
| **SCL** | **GPIO 22** | Línea de reloj I2C por defecto |

```
  +------------------------+             +--------------------+
  |  ESP32 DevKit (30P)    |             |  LCD 16x2 + I2C    |
  |                        |             |                    |
  |             VIN / 5V   |------------>| VCC                |
  |             GND        |------------>| GND                |
  |             GPIO 21    |------------>| SDA                |
  |             GPIO 22    |------------>| SCL                |
  +------------------------+             +--------------------+

```

---

## 4. Implementación en Software (Arduino IDE)

Para controlar el dispositivo en el entorno de desarrollo Arduino IDE (compatible tanto con plataformas AVR como ESP32), se utiliza la librería `LiquidCrystal_I2C` (Arduino Foundation, 2023).

### 4.1. Código de Ejemplo Avanzado (Creación de Caracteres y Animación)

```cpp
/*☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄
☄                                                                            ☄
☄      ☘ DATOS GENERALES:                                                    ☄
☄      NOMBRE:      Uso básico pantalla LCD con módulo I2C.                  ☄
☄      FECHA:       16 de febrero de 2024.                                   ☄
☄      VERSIÓN:     1.0.                                                     ☄
☄                                                                            ☄
☄      AUTOR:       M. en C. Esli Castellanos Berján.                        ☄
☄      E-MAIL:      esli_castellanos@ucol.mx.                                ☄
☄      COMPAÑÍA:    Universidad de Colima - Facultad de Telemática.          ☄
☄                                                                            ☄
☄      uC:          ESP32-D0WD Dual Core.                                    ☄
☄      Nombre:      ESP32-S.                                                 ☄
☄                                                                            ☄
☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄
☄                                                                            ☄
☄      ☘ DESCRIPCIÓN DEL PROGRAMA:                                           ☄
☄      Arquitectura de software para configurar y mostrar información        ☄
☄      en la pantalla LCD 16x2 con módulo I2C.                               ☄
☄      Voltaje de operación pantalla LCD I2C: 5V                             ☄
☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄
☄                                                                            ☄
☄      ☘ NOTAS:                                                              ☄
☄      ESP32 requiere instalar el driver para el USB Bridge.                 ☄
☄      Cuando no sube automáticamente el código hay que dejar presionado     ☄
☄      el botón "boot" cuando aparezca la barra de "conecting..".            ☄
☄                                                                            ☄
☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄*/

/*~ TIPS:~*/
/*~ Página para crear iconos personalizados ~*/
/*~ https://maxpromer.github.io/LCD-Character-Creator/ ~*/

/*~             Distribución física de los sedmentos de la pantalla           ~*/
/*~ Filas: 1  2   3  4   5  6   7  8   9  10 11  12 13  14 15  16  Columnas:  ~*/
/*~       ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛  1          ~*/
/*~       ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛  2          ~*/

/*~                     Cantidad de pixeles por segmento 5 X 8 = 40        ~*/

                                /*~ ⬛⬛⬛⬛⬛~*/
                                /*~ ⬛⬛⬛⬛⬛~*/
                                /*~ ⬛⬛⬛⬛⬛~*/
                                /*~ ⬛⬛⬛⬛⬛~*/
                                /*~ ⬛⬛⬛⬛⬛~*/
                                /*~ ⬛⬛⬛⬛⬛~*/
                                /*~ ⬛⬛⬛⬛⬛~*/
                                /*~ ⬛⬛⬛⬛⬛~*/


/*~             Distribución lógica de los sedmentos de la pantalla           ~*/
/*~ Filas: 0  1   2  3   4  5   6  7   8  9  10  11 12  13 14  15  Columnas:  ~*/
/*~       ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛  0          ~*/
/*~       ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛ ⬛  1          ~*/

#include <Wire.h>               /*~ Librería I2C ~*/
#include <LiquidCrystal_I2C.h>  /*~ Librería LCD ~*/

/*~ Los siguientes arrays contienen un caracter, es decir se indica que pixel se enciendo o apaga dependiendo si es 1 o 0 ~*/
/*~ Icono o caracter 1 ~*/
byte caracter1 [ ] = {
  B01110,             /*~ ⬜⬛⬛⬛⬜~*/
  B01010,             /*~ ⬜⬛⬜⬛⬜~*/
  B01110,             /*~ ⬜⬛⬛⬛⬜~*/
  B11111,             /*~ ⬛⬛⬛⬛⬛~*/
  B00100,             /*~ ⬜⬜⬛⬜⬜~*/
  B00100,             /*~ ⬜⬜⬛⬜⬜~*/
  B01010,             /*~ ⬜⬛⬛⬛⬜~*/
  B10001              /*~ ⬛⬜⬜⬜⬛~*/
};

/*~ Icono o caracter 2 ~*/
byte caracter2 [ ] = {
  B11111,             /*~ ⬛⬛⬛⬛⬛~*/
  B10001,             /*~ ⬛⬜⬜⬜⬛~*/
  B10001,             /*~ ⬛⬜⬜⬜⬛~*/
  B11111,             /*~ ⬛⬛⬛⬛⬛~*/
  B11111,             /*~ ⬛⬛⬛⬛⬛~*/
  B11111,             /*~ ⬛⬛⬛⬛⬛~*/
  B11111,             /*~ ⬛⬛⬛⬛⬛~*/
  B11011              /*~ ⬛⬛⬜⬛⬛~*/
};

 
LiquidCrystal_I2C lcd ( 0x27, 16, 2 );  /*~ Instancia de la clase para el manejo de la pantalla ( Dirección I2C, cantidad de columnas, cantidad de filas ) ~*/

void setup ( void ) {
  
  lcd.init ( );                       /*~ Inicializar la pantalla LCD ~*/
  
  lcd.createChar ( 0, caracter1 );    /*~ Indicar al programa que genere un caracter a partir del array de bits. ~*/
  lcd.createChar ( 1, caracter2 );    /*~ Indicar al programa que genere otro un caracter. ~*/
  
}

void loop ( void ) {
  
  lcd.backlight ( );                  /*~ Encender la luz de fondo. ~*/
    delay ( 1000 );                   /*~ Esperar 1 segundo. ~*/
  
  lcd.noBacklight ( );                /*~ Apagar la luz de fondo. ~*/
    delay ( 1000 );                   /*~ Esperar 1 segundo. ~*/

  lcd.backlight ( );                  /*~ Encender la luz de fondo. ~*/ 
  lcd.setCursor ( 0, 0 );             /*~ ( columnas, filas) Ubicamos el cursor en la primera posición(columna:0) de la primera línea(fila:0) ~*/
  lcd.write ( 0 );                    /*~ Mostramos nuestro primer icono o caracter ~*/
    delay ( 1000 );                   /*~ Esperar 1 segundo ~*/
  lcd.clear ( );                      /*~ Limpiar pantalla ~*/

  lcd.setCursor ( 0, 1 );             /*~ ( columnas, filas) Ubicamos el cursor en la primera posición(columna:0) de la segunda línea(fila:1) ~*/
  lcd.write ( 1 );                    /*~ Mostramos nuestro segundo icono o caracter ~*/
    delay ( 1000 );                   /*~ Esperar 1 segundo ~*/
  lcd.clear ( );                      /*~ Limpiar pantalla ~*/

  lcd.setCursor ( 0, 0 );             /*~ ( columnas, filas) Ubicamos el cursor en la primera posición(columna:0) de la primera línea(fila:0) ~*/
  lcd.print ( "Bienvenido" );         /*~ Mostrar una cadena de texto (no exceder 16 caracteres por línea)~*/
   delay ( 1000 );                    /*~ Esperar 1 segundo ~*/         
    
  for ( uint8_t i = 0; i < ( 40 ); i++ ) {  /*~ Este ciclo es para que se vea como se recorren los caracteres, si no es colocado se vería muy rápido ~*/
    
    lcd.scrollDisplayRight ( );       /*~ Recorrer caracteres de derecha a izquierda ~*/
     delay ( 100 );                   /*~ Esperar 100 milisegundos ~*/
    
  }
  
  for ( uint8_t i = 0; i < ( 40 ); i++ ) {  /*~ Este ciclo es para que se vea como se recorren los caracteres, si no es colocado se vería muy rápido ~*/
    
    lcd.scrollDisplayLeft ( );        /*~ Recorrer caracteres de izquierda a derecha ~*/
     delay ( 100 );                   /*~ Esperar 100 milisegundos ~*/
    
  }
  
  lcd.clear ( );                      /*~ Limpiar pantalla ~*/
  
  
}

```

---

### 4.2. Escáner de Direcciones I2C (Herramienta de Diagnóstico)

Si la pantalla no muestra ningún texto al cargar el programa, es posible que la dirección I2C no sea `0x27`. Puedes cargar este programa escáner en tu ESP32 o Arduino para verificar la dirección exacta a través del Monitor Serie (Santos & Santos, 2019):

```cpp
#include <Wire.h>

void setup() {
  Wire.begin(); // En ESP32 usará GPIO21 (SDA) y GPIO22 (SCL)
  Serial.begin(115200);
  while (!Serial);
  Serial.println("\nEscaneando bus I2C...");
}

void loop() {
  byte error, address;
  int nDevices = 0;

  for (address = 1; address < 127; address++) {
    Wire.beginTransmission(address);
    error = Wire.endTransmission();

    if (error == 0) {
      Serial.print("Dispositivo I2C encontrado en la direccion 0x");
      if (address < 16) Serial.print("0");
      Serial.print(address, HEX);
      Serial.println(" !");
      nDevices++;
    }
  }
  if (nDevices == 0) Serial.println("No se encontraron dispositivos I2C\n");
  delay(5000);
}

```

---

## 5. Diagnóstico y Solución de Problemas

1. **Pantalla encendida pero solo muestra bloques rectangulares blancos:**
* Ajusta el potenciómetro azul en la parte trasera del módulo I2C utilizando un destornillador plano fino hasta que las letras sean claramente visibles (Monk, 2016).


2. **Luz de fondo apagada:**
* Verifica que el jumper físico de dos pines presente en el módulo I2C esté colocado correctamente.


3. **Falta de retroiluminación o caracteres tenues en ESP32:**
* Asegúrate de alimentar el módulo desde el pin **VIN / 5V** del ESP32 y no desde el pin de **3.3V**, ya que el LCD requiere $5\text{V}$ para funcionar óptimamente (Santos & Santos, 2019).


4. **Error de comunicación o pantalla bloqueada:**
* Ejecuta el escáner I2C para confirmar si la dirección asignada en la inicialización (`0x27` o `0x3F`) es la correcta.



---

## Referencias

* Arduino Foundation. (2023). *LiquidCrystal_I2C Library Reference*. Arduino Documentation. [https://docs.arduino.cc/](https://docs.arduino.cc/)
* Barrett, S. F. (2020). *Arduino Microcontroller Processing for Everyone!* (4th ed.). Morgan & Claypool Publishers. [https://doi.org/10.2200/S00985ED1V01Y202001DCS058](https://www.google.com/search?q=https://doi.org/10.2200/S00985ED1V01Y202001DCS058)
* Espressif Systems. (2022). *ESP32 Series Datasheet* (Version 4.1). Espressif Documentation. [https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf)
* Monk, S. (2016). *Programming Arduino: Getting Started with Sketches* (2nd ed.). McGraw-Hill Education.
* Santos, R., & Santos, S. (2019). *ESP32 with I2C LCD Display (Arduino IDE)*. Random Nerd Tutorials. [https://randomnerdtutorials.com/esp32-esp8266-i2c-lcd-arduino-ide/](https://randomnerdtutorials.com/esp32-esp8266-i2c-lcd-arduino-ide/)
* Texas Instruments. (2015). *PCF8574 Remote 8-Bit I/O Expander for I2C Bus* (Data Sheet No. SCPS068J). [https://www.ti.com/lit/ds/symlink/pcf8574.pdf](https://www.ti.com/lit/ds/symlink/pcf8574.pdf)