---
title: "Medidores Power Quality IEC 61000-4-30 Clase A: selección e integración"
description: "Análisis técnico de los analizadores de calidad de red Clase A según IEC 61000-4-30 Ed.3/Ed.4: parámetros, ventanas de agregación, límites EN 50160 e integración SCADA."
pubDate: 2026-12-01
keywords: ["medidor calidad red IEC 61000-4-30 clase A", "power quality SCADA", "analizador armónicos IEC 61000-4-7", "flicker Pst Plt IEC 61000-4-15", "EN 50160 límites tensión"]
author: "Editor"
---

En instalaciones industriales con cargas no lineales, variadores de frecuencia, hornos de arco o grandes motores, la calidad de red no es un indicador de gestión energética secundario: es un dato de ingeniería que condiciona la selección del transformador, la coordinación de protecciones y el dimensionado del banco de condensadores. Cuando se producen disparos de protecciones de causa desconocida, averías prematuras en condensadores o penalizaciones por reactiva, el primer paso siempre es un registro de calidad según **IEC 61000-4-30 Clase A**.

La norma **IEC 61000-4-30:2015 (Ed.3)** —adoptada como **UNE-EN 61000-4-30:2015** en España— define los métodos de medida, ventanas de agregación y requisitos de incertidumbre para cada parámetro de calidad de red en corriente alterna. En octubre de 2025 se publicó la **Ed.4** (IEC 61000-4-30:2025), que incorpora nuevas funciones de medida de corriente y actualiza los requisitos de RVC. La Ed.3 sigue siendo la referencia vigente en la mayoría de contratos de distribución en España.

## IEC 61000-4-30 Clase A: alcance y jerarquía normativa

La norma define tres clases de rendimiento para equipos de medida de calidad:

| Clase | Uso típico | Precisión requerida | Norma de referencia |
|-------|-----------|---------------------|---------------------|
| **A** | Verificación contractual, arbitraje, cumplimiento EN 50160 | Máxima (resultados comparables entre fabricantes) | IEC 61000-4-30 + IEC 62586-2 |
| **S** | Monitorización estadística en campo | Intermedia | IEC 61000-4-30 |
| **B** | Encuestas generales, equipos portátiles básicos | Mínima | IEC 61000-4-30 (deprecated en Ed.4) |

Solo los equipos **Clase A** garantizan que dos instrumentos distintos de distintos fabricantes, midiendo el mismo fenómeno en el mismo punto, darán resultados numéricamente comparables. Esta propiedad es imprescindible cuando el registro tiene valor contractual frente a la distribuidora o se usa para demostrar el cumplimiento de **EN 50160** ante la CNMC.

La certificación de conformidad Clase A debe estar emitida por laboratorio acreditado. En España, los laboratorios acreditados por **ENAC** bajo la norma **IEC 62586-2** son la referencia válida. No es suficiente que el fabricante declare la clase en el datasheet: exige certificado de ensayo.

## Parámetros medidos y ventanas de agregación en Clase A

La norma fija los intervalos de agregación para cada parámetro. No se puede elegir la ventana libremente: está normalizada.

### Frecuencia

- Ventana de medida: **10 s** (valor instantáneo cada 10 segundos)
- Incertidumbre Clase A: **±10 mHz**
- Límites EN 50160 en BT interconectada: **50 Hz ±1 %** (95 % del tiempo en intervalos de 10 s durante una semana); **+4/−6 %** sin restricción temporal

### Magnitud de tensión (Urms)

- Intervalo de agregación básico: **10/12 ciclos** (200 ms a 50 Hz) → el llamado "interval de un ciclo"
- Agregaciones superiores: **3 s, 10 min, 2 horas**
- Incertidumbre Clase A: **≤ 0,1 % de Un**
- Límite EN 50160 en BT: **±10 % de Un** durante el 95 % del tiempo en intervalos de 10 min

### Flicker: Pst y Plt (IEC 61000-4-15)

La medición de flicker en Clase A se delega a la **IEC 61000-4-15:2010**, que define el flicker-meter de referencia (modelo de percepción humana del parpadeo):

- **Pst (short-term)**: ventana de **10 minutos**
- **Plt (long-term)**: media cúbica de 12 valores consecutivos de Pst → ventana de **2 horas**
- Límite EN 50160: **Plt ≤ 1** durante el 95 % del tiempo semanal
- Umbral de alarma práctica: **Pst > 1,0** indica posible molestia en usuarios domésticos conectados al mismo nudo

### Armónicos e interarmónicos (IEC 61000-4-7)

La Clase A exige aplicar el **método de subgrupo armónico (Clase I)** de IEC 61000-4-7:

- Ventana DFT: **10/12 ciclos** (200 ms)
- Resolución espectral: **5 Hz** (bins de 5 Hz a 50 Hz)
- Agregación para estadísticas: valores cada **10 minutos** (media cuadrática de los valores de 200 ms dentro del intervalo)
- Se miden tensión y corriente hasta el **orden 50** (2500 Hz)

Límites de armónicos individuales de tensión según **EN 50160** (referidos a Un, percentil 95 % semanal):

| Orden | Límite (% de Un) | Orden | Límite (% de Un) |
|-------|-----------------|-------|-----------------|
| 3 | 5,0 % | 5 | 6,0 % |
| 7 | 5,0 % | 9 | 1,5 % |
| 11 | 3,5 % | 13 | 3,0 % |
| 15 | 0,5 % | 17 | 2,0 % |
| 19 | 1,5 % | 23 | 1,5 % |
| 25 | 1,5 % | > 25 impares | 0,2 + 0,5 % |
| **THDu** | **≤ 8 %** | Pares (2–24) | 0 – 2 % |

El **5.º y el 7.º armónico** son los más problemáticos en instalaciones con rectificadores de 6 pulsos (variadores, cargadores). Un variador de 630 kW no corregido puede inyectar un 5.º armónico de corriente del 25–30 % de la fundamental en la instalación.

### Desequilibrio de tensión

- Magnitud: **componente de secuencia negativa / componente de secuencia positiva** (método de componentes simétricas)
- Ventana: **10 minutos** (estadística del 95 % semanal)
- Límite EN 50160: **≤ 2 %** (hasta 3 % en algunas zonas con muchos usuarios monofásicos)
- Consecuencia práctica: un desequilibrio del 2 % produce un desequilibrio de corriente de **6–10 %** en motores de inducción por la asimetría de impedancias del circuito negativo (Z₂ ≈ Rr/2s con s ≈ 0 en vacío → Z₂ ≪ Z₁)

### Huecos, sobretensiones e interrupciones

- **Hueco** (dip): U < 90 % Un, duración entre 10 ms y 1 min
- **Sobretensión** (swell): U > 110 % Un, duración entre 10 ms y 1 min
- **Interrupción**: U < 1 % Un, duración > 10 ms
- El analizador Clase A registra cada evento con **timestamp UTC**, duración, profundidad y fase afectada
- EN 50160 no establece límites cuantitativos para huecos (estadísticos anuales), pero la curva **CBEMA/ITIC** es el criterio de referencia para equipos sensibles

### Cambios rápidos de tensión (RVC)

Introducidos como parámetro obligatorio de Clase A en **Ed.3** y ampliados en **Ed.4**:

- Cambio > 3,3 % en < 200 ms que no clasifica como hueco ni swell
- Relevante en instalaciones con hornos de arco, motores de gran inercia o conexión de baterías

## Criterios de selección del analizador de calidad

La selección de un analizador Clase A debe atender a los siguientes parámetros de ingeniería:

**1. Certificación**
- Exigir certificado **IEC 62586-2** emitido por laboratorio acreditado (ENAC, DAkkS, UKAS)
- Verificar la **edición** del certificado (Ed.3 o Ed.4): no confundir declaraciones del fabricante con certificados

**2. Entradas de medida**

| Parámetro | Requisito mínimo Clase A |
|-----------|------------------------|
| Canales de tensión | 4 (3 fases + neutro o 3V sin neutro) |
| Canales de corriente | 4 (3 fases + neutro) mediante TI clase 0,5 o 1 |
| Rango de tensión | Hasta 690 V ac o con divisores para MT |
| Rango de corriente | Adaptable a TI de 1 A o 5 A secundario |
| Ancho de banda | ≥ 2500 Hz (hasta armónico 50) |
| Resolución ADC | ≥ 16 bits |

**3. Almacenamiento y timestamping**
- Sincronización GPS o **IEEE 1588 PTPv2** (precisión ≤ 1 ms) para correlacionar eventos en distintos puntos de medida
- Capacidad de almacenamiento local ≥ 1 GB (ciclo continuo de 10-min-aggregates más eventos transitorios)

**4. Protocolos de comunicación**
- **Modbus RTU/TCP**: el más extendido en cuadros BT con PLC o SCADA básico. Registros normalizados por fabricante (no existe un mapa estándar universal)
- **DNP3**: requerido por distribuidoras y sistemas SCADA de subestaciones
- **IEC 61850 GOOSE / MMS**: para subestaciones digitales con arquitectura IEC 61850 (ver la norma **IEC 62586-1** para el modelo de datos del PQM en IEC 61850)
- **IEC 61968 / IEC 61970 (CIM)**: para integración en sistemas EMS/DMS de red

**5. Montaje y sección de los conductores secundarios de TI**
- Cable de señal desde bornas del TI al analizador: sección mínima **2,5 mm²** Cu, longitud máxima según carga nominal del TI (carga del secundario ≤ carga nominal del TI de clase 0,5 para no degradar la clase)
- En instalaciones de MT, usar **TI de protección/medida doble núcleo**: el núcleo de clase 0,5S o 0,2S para el analizador, el núcleo 5P para protecciones

## Integración con SCADA: arquitectura y puntos clave

Un analizador Clase A aislado que solo almacena en tarjeta SD aporta poco a la gestión energética. La integración en SCADA requiere:

**Arquitectura mínima:**
```
Analizador PQM → Switch industrial → Concentrador Modbus TCP / OPC-UA Server → SCADA / Historian
```

- El **OPC-UA** (IEC 62541) está reemplazando a Modbus TCP en instalaciones nuevas por su modelo de datos estructurado y seguridad integrada
- Para registros históricos de larga duración, el estándar **PQDIF** (IEEE 1159.3) permite intercambiar registros de calidad entre plataformas de distintos fabricantes

**Alarmas recomendadas:**
- THDu > 5 % (aviso previo antes del límite EN 50160 del 8 %)
- Desequilibrio > 1 % (aviso antes del límite del 2 %)
- Plt > 0,8 (aviso antes del límite 1,0)
- Hueco con duración > 100 ms y profundidad > 20 % (evaluar coordinación con protecciones del proceso)

**Ubicación óptima de los puntos de medida:**
1. **En el embarrado principal BT del transformador** (punto de acoplamiento común, PCC): permite verificar el cumplimiento EN 50160 frente a la distribuidora
2. **En el embarrado de cargas perturbadoras** (drives, hornos): cuantifica la emisión de cada carga (método de diferencia de flujos de potencia armónica)
3. **En el embarrado de compensación** (banco de condensadores): detecta resonancia armónica antes de que provoque averías (incremento de corriente capacitiva a frecuencias de resonancia)

## Conclusión

La decisión de instalar un analizador de calidad Clase A no es un lujo de proyecto: es el primer instrumento de diagnóstico antes de dimensionar filtros activos, sustituir condensadores que se averían sin causa aparente o justificar el porqué de disparos de protección en variadores. Los puntos accionables para el ingeniero son: exigir certificación **IEC 62586-2** al equipo, verificar que el TI que alimenta el analizador sea de **clase 0,5S o mejor**, y asegurar sincronización horaria **IEEE 1588** si hay más de un punto de medida en la instalación. Con esas tres condiciones, el registro tiene validez contractual y base técnica suficiente para cualquier acción correctora.
