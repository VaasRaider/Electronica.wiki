# Familia de Sensores de Gas Serie MQ

Los sensores de gas de la **serie MQ** son dispositivos electroquímicos basados en semiconductores de dióxido de estaño ($\text{SnO}_2$). Al calentarse en aire limpio, la conductividad del dióxido de estaño es baja; sin embargo, al aumentar la concentración de gases reductores o contaminantes, la conductividad del sensor se eleva en proporción directa a la concentración de gas presente (Liu et al., 2012).

Estos sensores se comercializan habitualmente en módulos breakout que integran un elemento calefactor interno, un potenciómetro de ajuste y un comparador de voltaje (habitualmente el **LM393**), lo que permite obtener tanto una salida analógica proporcionales al nivel de gas (A0) como una salida digital con umbral configurable (D0) (Hanwei Electronics, 2014).

---

## 1. Tabla Comparativa de la Familia de Sensores MQ

Cada variante dentro de la serie MQ posee una capa de material sensible con diferente dopaje para presentar máxima sensibilidad a gases específicos (Hanwei Electronics, 2015).

| Modelo | Gas Principal Detectado | Gases Secundarios / Sensibilidad | Aplicaciones Comunes |
| --- | --- | --- | --- |
| **MQ-2** | Humo, GLP (Gas Licuado) | Propano, Butano, Metano, Alcohol, $H_2$ | Alarmas residenciales de humo y fugas |
| **MQ-3** | Alcohol (Etanol) | Vapor de alcohol, Hexano | Alcoholímetros electrónicos, control de acceso |
| **MQ-4** | Metano ($CH_4$), Gas Natural | GLP, Fuga de gas de ciudad | Estaciones de monitoreo de gas natural / GNC |
| **MQ-5** | GLP, Gas Natural | Gas de ciudad, Monóxido de carbono | Detección industrial de gas combustible |
| **MQ-6** | GLP, Isobutano, Propano | Pequeña sensibilidad a metano y alcohol | Alarmas de cocina y garrafas de gas |
| **MQ-7** | Monóxido de Carbono ($CO$) | Hidrógeno, LPG | Monitor de intoxicación por CO en hogares |
| **MQ-8** | Hidrógeno ($H_2$) | Alcohol, GLP (Baja interferencia) | Monitoreo en celdas de combustible e industria |
| **MQ-9** | Monóxido de Carbono ($CO$) | Gases Inflamables, Metano | Detección mixta de incendios y fugas de gas |
| **MQ-131** | Ozono ($O_3$) | Cloro ($Cl_2$), Óxidos de nitrógeno ($NO_x$) | Monitoreo de calidad de aire y esterilización |
| **MQ-135** | Calidad del Aire ($NH_3$, $NO_x$) | Alcohol, Benceno, Humo, $CO_2$ | Estaciones ambientales y purificadores de aire |
| **MQ-136** | Sulfuro de Hidrógeno ($H_2S$) | Monóxido de carbono, Gas de alcantarilla | Seguridad en drenajes, tuberías e industria |
| **MQ-137** | Amoníaco ($NH_3$) | Compuestos orgánicos volátiles | Monitoreo en granjas, refrigeración e industria |
| **MQ-138** | Benceno, Tolueno, Acetona | Formaldehído, Vapores orgánicos | Calidad de aire interior y laboratorios |

---

## 2. Especificaciones Técnicas Generales

A pesar de las diferencias de detección entre modelos, todos los módulos de la serie MQ comparten la misma infraestructura de hardware y requerimientos eléctricos (Hanwei Electronics, 2014):

* **Tensión de Alimentación del Calentador ($V_H$):** $5\text{V DC} \pm 0.1\text{V}$ (Requiere corriente constante para mantener el elemento a temperatura de reacción).
* **Consumo de Corriente / Potencia:** ~$150\text{mA} - 180\text{mA}$ (~$800\text{mW} - 900\text{mW}$).
* **Tiempo de Precalentamiento (Burn-in):**
* *Uso continuo:* $20 - 60$ segundos para lecturas estables.
* *Primer uso / almacenamiento prolongado:* $24 - 48$ horas de precalentamiento.


* **Resistencia Interna del Sensor ($R_S$):** Varía según la concentración de gas ($2\text{k}\Omega - 20\text{k}\Omega$ en presencia de gas).
* **Resistencia de Carga ($R_L$):** Ajustable en el módulo PCB (habitualmente $10\text{k}\Omega - 47\text{k}\Omega$).
* **Salidas:**
* **Analógica (A0):** Voltaje entre $0.1\text{V}$ y $4.8\text{V}$ directamente proporcional a la concentración de gas.
* **Digital (D0):** Salida TTL ($0\text{V} / 5\text{V}$) con umbral configurable vía potenciómetro integrado.



---

## 3. Arquitectura y Mapeo de Pines

La gran mayoría de los módulos comerciales MQ cuentan con la misma distribución de 4 pines en su interfaz header.

```
                  Módulo de la Serie MQ (Vista Posterior)
               +-------------------------------------------+
               |  +--------------------+                   |
               |  |  Potenciómetro     |                   |
               |  |  de Sensibilidad   |  [LM393]          |
               |  +--------------------+                   |
               |                                           |
               |    [VCC]    [GND]    [D0]    [A0]         |
               +------|--------|-------|-------|-----------+
                      |        |       |       |
                     +5V      GND    Digital Analógico

```

### Pines de Interfaz del Módulo:

* **VCC:** Alimentación $+5\text{V DC}$ (Crucial para el correcto funcionamiento del elemento calefactor interno).
* **GND:** Tierra del sistema ($0\text{V}$).
* **D0 (Digital Output):** Salida binaria del comparador LM393. Pasa de `HIGH` a `LOW` (o viceversa) al superar el umbral fijado con el potenciómetro.
* **A0 (Analog Output):** Salida de voltaje variable proporcional a la variación de resistencia del sensor ($R_S$).

---

## 4. Conexión de Hardware

### 4.1. Conexión con Arduino UNO

Como Arduino UNO trabaja nativamente con lógica de $5\text{V}$, tanto la alimentación como la lectura analógica directa se realizan sin componentes adicionales (Monk, 2016).

```
  +------------------+             +--------------------+
  |   Arduino UNO    |             |   Módulo MQ-x      |
  |                  |             |                    |
  |               5V |------------>| VCC                |
  |              GND |------------>| GND                |
  |          Pin A0  |------------>| A0 (Analógico)     |
  |          Pin D2  |------------>| D0 (Digital)       |
  +------------------+             +--------------------+

```

---

### 4.2. Conexión con ESP32 DevKit V1 (Modelo de 30 Pines)

El **ESP32** requiere especial atención al conectar sensores analógicos de $5\text{V}$ (Santos & Santos, 2020):

1. **Alimentación:** El elemento calefactor del sensor MQ **necesita $5\text{V}$** para funcionar correctamente. Debe conectarse al pin **VIN / 5V** del ESP32.
2. **Protección de Entrada Analógica (A0):** El convertidor analógico-digital (ADC) del ESP32 tolera un máximo de $3.3\text{V}$. Dado que la salida A0 del módulo MQ puede entregar hasta $5\text{V}$ cuando hay altas concentraciones de gas, **es altamente recomendable colocar un divisor de voltaje** (o al menos un divisor con resistencias de $10\text{k}\Omega$ y $20\text{k}\Omega$) entre el pin A0 del módulo y el GPIO del ESP32 para escalar la señal de $5\text{V}$ a un máximo de $3.3\text{V}$ (Santos & Santos, 2020).
3. **Pines recomendados:** En el ESP32, se recomienda usar pines del **ADC1** (como GPIO 34, 35, 32 o 33), ya que los pines del ADC2 no pueden utilizarse cuando la conectividad Wi-Fi está activa (Espressif Systems, 2022).

#### Tabla de Conexiones ESP32 (30 Pines) - Sensor MQ:

| Pin Sensor MQ | Conexión | Pin ESP32 (30 Pines) | Descripción |
| --- | --- | --- | --- |
| **VCC** | Directa | **VIN / 5V** | Alimentación del calentador ($5\text{V}$) |
| **GND** | Directa | **GND** | Tierra común |
| **A0** | Vía Divisor de Tensión* | **GPIO 34** (ADC1) | Lectura analógica de gas |
| **D0** | Directa | **GPIO 18** | Lectura digital de umbral |

**Divisor de tensión sugerido para A0: $R_1 = 10\text{k}\Omega$ entre A0 y GPIO 34; $R_2 = 20\text{k}\Omega$ entre GPIO 34 y GND.*

```
  +------------------------+             +--------------------+
  |  ESP32 DevKit (30P)    |             |   Módulo MQ-x      |
  |                        |             |                    |
  |             VIN / 5V   |------------>| VCC                |
  |             GND        |---+-------->| GND                |
  |                        |   |         |                    |
  |             GPIO 18    |<--|---------| D0 (Digital)       |
  |                        |   |         |                    |
  |                        |  [R2:20k]   |                    |
  |                        |   |         |                    |
  |             GPIO 34    |<--+--[R1:10k]-- A0 (Analógico)   |
  +------------------------+             +--------------------+

```

---

## 5. Implementación en Software (Arduino IDE)

### 5.1. Código Completo de Lectura Analógica y Digital (ESP32 / Arduino)

```cpp
/*☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄
☄                                                                            ☄
☄      ☘ DATOS GENERALES:                                                    ☄
☄      NOMBRE:      Lectura y monitoreo general de sensores serie MQ.       ☄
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
☄      Arquitectura de software para muestrear la salida analógica (A0)      ☄
☄      y digital (D0) de cualquier sensor de la serie MQ (MQ-2, MQ-7,       ☄
☄      MQ-135, etc.), aplicando un promedio de lecturas para filtrado.      ☄
☄      Voltaje de operación sensor MQ: 5V DC                                 ☄
☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄
☄                                                                            ☄
☄      ☘ NOTAS:                                                              ☄
☄      Se recomienda precalentar el sensor al menos 20 segundos antes        ☄
☄      de tomar lecturas válidas.                                           ☄
☄      Ajustar la constante MUESTRAS según la precisión deseada.            ☄
☄                                                                            ☄
☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄☄*/

// Definición de pines para ESP32 (Ajustar si se usa Arduino UNO: A0 y 2)
const uint8_t PIN_ANALOGICO = 34; /*~ Pin ADC1 para entrada analógica A0 ~*/
const uint8_t PIN_DIGITAL   = 18; /*~ Pin GPIO para entrada digital D0 ~*/

const uint8_t MUESTRAS     = 10; /*~ Número de lecturas para promediar el ruido ~*/

void setup ( void ) {
  Serial.begin ( 115200 );
  
  pinMode ( PIN_DIGITAL, INPUT );
  
  Serial.println ( "===========================================" );
  Serial.println ( "  Iniciando Calentamiento de Sensor MQ...  " );
  Serial.println ( "===========================================" );
  
  // Tiempo de espera básico para estabilizar el filamento (20 segundos)
  delay ( 20000 ); 
  Serial.println ( "Sensor preparado para muestreo." );
}

void loop ( void ) {
  uint32_t sumaLecturas = 0;
  
  // Muestreo analógico con filtrado por promedio
  for ( uint8_t i = 0; i < MUESTRAS; i++ ) {
    sumaLecturas += analogRead ( PIN_ANALOGICO );
    delay ( 10 );
  }
  
  uint16_t valorPromedio = sumaLecturas / MUESTRAS;
  bool estadoDigital = digitalRead ( PIN_DIGITAL );
  
  // Convertir lectura a voltaje aproximado en el pin ADC
  // ESP32: ADC de 12 bits (0 - 4095) referencia 3.3V
  float voltajeADC = ( valorPromedio * 3.3 ) / 4095.0; 

  Serial.print ( "Lectura ADC: " );
  Serial.print ( valorPromedio );
  Serial.print ( " | Voltaje Estimado: " );
  Serial.print ( voltajeADC, 2 );
  Serial.print ( "V | Alarma Digital (D0): " );
  
  if ( estadoDigital == LOW ) { // La mayoría de módulos LM393 conmutan a LOW al activar alarma
    Serial.println ( "¡DETECTADO! (Supera Umbral)" );
  } else {
    Serial.println ( "Normal (Bajo Umbral)" );
  }

  delay ( 1000 ); /*~ Muestreo cada 1 segundo ~*/
}

```

---

## 6. Diagnóstico y Solución de Problemas

1. **El módulo MQ se calienta físicamente al estar conectado:**
* **Comportamiento Normal:** Todos los sensores MQ incorporan un filamento interno de calentamiento para alcanzar la temperatura operativa de la capa semiconductora de $\text{SnO}_2$ (Hanwei Electronics, 2014). Es completamente normal que la cápsula metálica se sienta tibia/caliente al tacto.


2. **Las lecturas analógicas son inestables o fluctúan excesivamente:**
* **Causa:** El sensor requiere un periodo de estabilización (*burn-in*). Deja el módulo alimentado con $5\text{V}$ continuos durante $12 - 24$ horas si es nuevo.
* **Fuente de alimentación insuficiente:** Asegúrate de que la fuente de $5\text{V}$ proporcione suficiente corriente (mínimo $200\text{mA}$ dedicados para el sensor).


3. **El pin D0 permanece siempre encendido o siempre apagado:**
* **Solución:** Utiliza un destornillador plano de precisión para calibrar el potenciómetro azul en la parte trasera del módulo hasta que el LED indicador de salida digital conmute al nivel deseado en presencia de aire limpio.


4. **En ESP32 la lectura analógica da valores máximos sostenidos ($4095$):**
* **Causa:** El voltaje que ingresa por A0 supera los $3.3\text{V}$ del límite tolerable del ADC. Instala el divisor de tensión recomendado ($10\text{k}\Omega / 20\text{k}\Omega$) entre A0 y el GPIO del ESP32 (Santos & Santos, 2020).



---

## Referencias

* Espressif Systems. (2022). *ESP32 Series Datasheet* (Version 4.1). Espressif Documentation. [https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf)
* Hanwei Electronics. (2014). *Technical Data: MQ-2 Gas Sensor* (Data Sheet No. MQ-2-V2.0). Zhengzhou Hanwei Electronics Co., Ltd. [http://www.hanwei-elec.com/](https://www.google.com/search?q=http://www.hanwei-elec.com/)
* Hanwei Electronics. (2015). *Technical Data: MQ-135 Gas Sensor* (Data Sheet No. MQ-135-V1.4). Zhengzhou Hanwei Electronics Co., Ltd. [http://www.hanwei-elec.com/](https://www.google.com/search?q=http://www.hanwei-elec.com/)
* Liu, X., Cheng, S., Liu, H., Hu, S., Zhang, D., & Bai, H. (2012). *A survey on gas sensing technology*. Sensors, 12(7), 9635–9665. [https://doi.org/10.3390/s120709635](https://www.google.com/search?q=https://doi.org/10.3390/s120709635)
* Monk, S. (2016). *Programming Arduino: Getting Started with Sketches* (2nd ed.). McGraw-Hill Education.
* Santos, R., & Santos, S. (2020). *ESP32 with MQ Gas Sensors (Arduino IDE)*. Random Nerd Tutorials. [https://randomnerdtutorials.com/esp32-mq2-gas-smoke-sensor/](https://www.google.com/search?q=https://randomnerdtutorials.com/esp32-mq2-gas-smoke-sensor/)