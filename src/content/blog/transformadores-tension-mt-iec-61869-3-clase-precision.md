---
title: "Transformadores de tensión inductivos en MT: IEC 61869-3"
description: "Guía técnica de transformadores de tensión inductivos en MT: clases de precisión 0.1-3P-6P, factor de tensión nominal, carga en VA y criterios de selección según IEC 61869-3."
pubDate: 2026-12-07
keywords: ["transformador tension inductivo MT IEC 61869-3 clase precision", "TT tension clase 0.2 0.5 medida proteccion", "factor tension nominal FVN red neutro aislado", "burden VA transformador tension subestacion MT"]
author: "Editor"
---

El transformador de tensión inductivo (TT o VT, *voltage transformer*) es el elemento que permite referir la tensión de red a un nivel secundario seguro y normalizado para los instrumentos de medida y los relés de protección. Un error en su clase de precisión o en el factor de tensión nominal se traduce en errores de facturación energética o, en el peor caso, en la ceguera de las protecciones ante una falta monofásica a tierra. IEC 61869-3:2011 —que reemplaza a IEC 60044-2:1997— es la norma de referencia que regula todos estos parámetros.

Esta guía se dirige a quienes deben especificar o verificar TT en instalaciones de media tensión (1-36 kV): desde la celda de medida de un transformador de distribución hasta la barra de una subestación con funciones de protección diferencial o de distancia.

---

## Parámetros normalizados por IEC 61869-3

IEC 61869-3 se lee conjuntamente con IEC 61869-1, que contiene los requisitos generales de transformadores de instrumento. El Parte 3 añade los requisitos específicos para transformadores de tensión inductivos (monofásicos y trifásicos) a frecuencias entre 15 Hz y 100 Hz.

### Tensiones secundarias normalizadas

La norma define tensiones secundarias nominales de **100 V** (conexión fase-fase) y **100/√3 ≈ 57,7 V** (conexión fase-tierra). En instalaciones existentes en España es frecuente encontrar 110 V o 110/√3 ≈ 63,5 V, herencia de equipos de la norma anterior; ambas siguen siendo aceptables pero no son los valores preferentes de IEC 61869-3.

La tensión primaria sigue la tabla de tensiones más elevadas para el material (Um): para redes españolas de distribución, los valores típicos son **15 kV, 20 kV y 36 kV**, con el TT especificado para la tensión de fase correspondiente (p. ej., 20 000/√3 / 100/√3 V en conexión monofásica).

### Cargas nominales (burden) normalizadas

La carga nominal en VA define el punto de trabajo para el que se garantiza la clase de precisión. Los valores normalizados por IEC 61869-3 son:

| Carga nominal (VA) | Impedancia equivalente a 100 V (Ω) |
|--------------------|-------------------------------------|
| 10 VA              | 1 000 Ω                             |
| 15 VA              | 667 Ω                               |
| 25 VA              | 400 Ω                               |
| 30 VA              | 333 Ω                               |
| 50 VA              | 200 Ω                               |
| 75 VA              | 133 Ω                               |
| 100 VA             | 100 Ω                               |
| 150 VA             | 67 Ω                                |
| 200 VA             | 50 Ω                                |
| 300 VA             | 33 Ω                                |
| 500 VA             | 20 Ω                                |

La clase de precisión se cumple cuando la carga conectada está entre el **25 % y el 100 %** de la carga nominal. Conectar una carga muy inferior (circuito secundario con pocos aparatos) no garantiza automáticamente mejor precisión: la inductancia magnetizante del núcleo produce un error de relación constante que no desaparece con carga baja.

---

## Clases de precisión para medida

Las clases de medida definen los límites de error en la relación de transformación (error de tensión) y en el desfase angular (error de fase) a la tensión nominal y dentro del rango de carga nominal:

| Clase | Error de tensión (%) | Error de fase (min) | Rango de tensión de ensayo |
|-------|---------------------|---------------------|---------------------------|
| 0,1   | ±0,1                | ±5                  | 80–120 % Un               |
| 0,2   | ±0,2                | ±10                 | 80–120 % Un               |
| 0,2S  | ±0,2                | ±10                 | 1–120 % Un                |
| 0,5   | ±0,5                | ±20                 | 80–120 % Un               |
| 0,5S  | ±0,5                | ±20                 | 1–120 % Un                |
| 1,0   | ±1,0                | ±40                 | 80–120 % Un               |
| 3,0   | ±3,0                | —                   | 80–120 % Un               |

Las clases **0,2S y 0,5S** (sufijo S, de *special*) extienden el cumplimiento de los límites desde el 1 % hasta el 120 % de la tensión nominal, en lugar del rango estándar 80–120 %. Son obligatorias en contadores de energía de clase 0,2S (IEC 62053-22) cuando la red puede operar a tensiones muy reducidas, como ocurre durante reenganche automático tras una falta.

### Aplicación a la medida fiscal en España

La normativa española de medida de energía eléctrica (Circular 2/2016 de la CNMC y sus revisiones) requiere para **contadores de medida en puntos frontera de MT** una clase de precisión del TT de al menos **0,2** (preferentemente 0,2S). Un TT clase 0,5 en un punto de suministro industrial con potencia contratada superior a 450 kW puede generar errores de facturación de hasta ±0,5 %, que se acumulan con los errores del transformador de corriente (IEC 61869-2) y del contador (IEC 62053-22).

---

## Clases de precisión para protección

Para las funciones de protección la norma define dos clases con límites válidos desde el 2 % de la tensión nominal hasta el valor de tensión correspondiente al factor de tensión nominal (FVN):

| Clase | Error de tensión (%) | Error de fase (min / centirradian) | Aplicación típica                        |
|-------|---------------------|-------------------------------------|------------------------------------------|
| 3P    | ±3,0                | ±120 min / ±6 crad                 | Protección de sobreintensidad, distancia |
| 6P    | ±6,0                | ±240 min / ±12 crad                | Protección de sobretensión, supervisión  |

Un TT clase 3P conectado a un relé de distancia (función ANSI 21) garantiza que el error en el módulo de impedancia medido no superará el ±3 % incluso con la tensión en falta reducida al 2 % de Un. Usar clase 6P en ese caso puede producir errores de ajuste de zona inadmisibles.

Nótese que **las clases de protección y de medida son independientes**: un TT puede tener dos núcleos, uno clase 0,2 (para medida) y otro clase 3P (para protecciones). Esta construcción es estándar en celdas de medida de subestación.

---

## Factor de tensión nominal (FVN)

El factor de tensión nominal (FVN, en inglés *rated voltage factor*) es el multiplicador que, aplicado a la tensión primaria nominal, da la tensión máxima que el TT debe soportar manteniendo sus requisitos térmicos y de precisión. Es el parámetro más crítico para redes de distribución en España.

### Tabla de FVN según IEC 61869-3

| FVN | Duración           | Condición de la red                                                              |
|-----|--------------------|---------------------------------------------------------------------------------|
| 1,2 | Continua           | Red con neutro efectivamente puesto a tierra (TN, TT con Rn baja)              |
| 1,5 | 30 s               | Red con neutro no efectivo, con reenganche automático ≤ 30 s                   |
| 1,5 | Continua           | Red con neutro efectivo + condición anterior en paralelo                        |
| 1,9 | 8 h                | Red con neutro aislado o compensado (bobina Petersen) sin reenganche rápido     |

### Implicación práctica para redes españolas de MT

Las redes de distribución de media tensión en España (15 kV, 20 kV) operan mayoritariamente con **neutro aislado o compensado mediante bobina Petersen** (reactancia de Petersen). En estas redes, ante una falta monofásica a tierra, las fases sanas se elevan a √3 veces su tensión de fase nominal y pueden mantener esa condición durante varias horas mientras se localiza la falta.

Un TT especificado con FVN = 1,2 en una red de neutro aislado quedará sometido a una tensión de 1,73 × Un durante la falta —muy por encima de su límite— con riesgo de saturación del núcleo, calentamiento excesivo y destrucción del aislamiento. El TT correcto en estas redes requiere **FVN = 1,9 / 8 h**.

La placa de características del TT debe indicar el FVN como parte del marcado. Un TT 20 000/√3 / 100/√3 V, clase 0,2/3P, 50/50 VA, FVN 1,9/8h es una especificación completa y correcta para un transformador de distribución de 20 kV en la red española.

---

## Criterios de selección en obra e ingeniería

Los siguientes criterios aplican directamente en la especificación técnica de un proyecto:

**1. Tensión más elevada para el material (Um):** seleccionar Um ≥ tensión de red (p. ej., Um = 24 kV para redes de 20 kV según IEC 60038). La prueba de tensión soportada a frecuencia industrial y el nivel de impulso atmosférico se derivan de Um según IEC 61869-1.

**2. FVN según tipo de red:** neutro aislado o Petersen → FVN 1,9/8h obligatorio. No especificar FVN 1,2 en estas redes aunque el TT sea más barato.

**3. Clase de precisión según uso:**
- Contadores de energía fiscal en MT: clase 0,2 o 0,2S
- Contadores de energía no fiscal (control interno): clase 0,5 o 0,5S
- Relés de sobreintensidad, sobretensión, dirección: clase 3P
- Relés de distancia (función ANSI 21): clase 3P (error ≤ 3 % en módulo de Z)
- Protección diferencial de barras (función ANSI 87B) que usa tensión de polarización: clase 3P

**4. Carga en VA:** calcular la carga real conectada al secundario (cables de conexión + impedancia de entrada de los aparatos). La carga debe estar entre el 25 % y el 100 % de la carga nominal. Para cables largos (> 20 m de RV-K 1,5 mm²) la impedancia del cable puede superar la carga de los aparatos.

**5. Conexión:**
- Monofásica fase-tierra: en instalaciones con neutro accesible. Permite tensión residual Vo para detección de falta tierra.
- Dos TT en V abierta (open-V): proporciona las tres tensiones de fase con solo dos TT. No permite tensión residual directa.
- Tres TT + triángulo abierto en secundario: detecta la tensión residual 3Vo. Obligatorio cuando el relé de falta tierra utiliza tensión de polarización.

**6. Verificación metrológica:** los TT para medida fiscal en España están sujetos a verificación inicial y periódica según el Reglamento de control metrológico (RD 244/2016). La clase debe estar marcada en la placa y el instrumento debe disponer de precintos de acceso al secundario.

---

## Conclusión

Especificar un transformador de tensión inductivo en MT no se reduce a elegir la relación de transformación. Los parámetros críticos son la clase de precisión (que determina el error máximo admisible en medida y en protección), el factor de tensión nominal (que debe ser 1,9/8h en redes de neutro aislado o Petersen, mayoritarias en España) y la carga nominal en VA (que debe ser al menos cuatro veces la carga real para mantenerse en el rango de garantía de precisión). Un TT subdimensionado en clase o con FVN inadecuado no es un ahorro: es una fuente de error de facturación o de fallo de protección con consecuencias económicas y de seguridad.

La norma IEC 61869-3:2011, complementada con IEC 61869-1 para los requisitos generales, es el documento de referencia completo para la especificación, ensayo y aceptación de estos equipos en instalaciones de cualquier nivel de tensión de media tensión.
