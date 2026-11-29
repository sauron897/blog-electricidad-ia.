---
title: "Verificación de continuidad del conductor PE: Rpe según IEC 60364-6"
description: "Métodos de medida, instrumentación y criterios de aceptación para la verificación de continuidad del conductor de protección PE/PEN según IEC 60364-6, ITC-BT-18 e IEC 61557."
pubDate: 2026-11-29
keywords: ["verificacion conductor proteccion PE", "continuidad PE IEC 60364-6", "medida Rpe instalacion BT", "ITC-BT-18 puesta a tierra verificacion"]
author: "Editor"
---

## Por qué falla la continuidad del PE y qué consecuencias tiene

Un conductor de protección (PE) con continuidad interrumpida anula la función de desconexión automática en caso de falta a tierra. En un sistema TN, si Rpe → ∞, la corriente de falta If = Uo / Zs cae a valores tan bajos que el MCB o el fusible no disparan en el tiempo máximo exigido por IEC 60364-4-41 y ITC-BT-24. El receptor queda bajo tensión de contacto próxima a Uo (230 V) indefinidamente.

Este fallo es especialmente insidioso porque la instalación funciona con normalidad en condiciones normales. Solo aparece al producirse la falta, momento en que la protección debería actuar y no lo hace. La verificación de continuidad es, por tanto, una comprobación de seguridad pasiva — no detectable en servicio normal — que la norma exige realizar tanto en la verificación inicial como en las periódicas.

IEC 60364-6:2016, adoptada en España como UNE-HD 60364-6:2017, incluye la continuidad de los conductores de protección como primer ensayo eléctrico en el apartado 61.3.2. La ITC-BT-18 del REBT remite a esta comprobación en su apartado sobre la verificación de las instalaciones de puesta a tierra. Para instalaciones de Categoría I (uso industrial con potencias ≥ 100 kW) la ITC-BT-05 exige esta verificación cada dos años.

---

## Principio físico: impedancia de bucle y desconexión automática

La protección contra contacto indirecto en sistemas TN se basa en garantizar que la corriente de falta monofásica provoque la desconexión automática del dispositivo de protección dentro del tiempo máximo fijado por la norma.

La condición necesaria es:

**Zs ≤ Uo / Ia**

Donde:
- Zs = impedancia del bucle de falta (Ω): incluye la impedancia de la fuente, el conductor de fase y el conductor de protección
- Uo = tensión nominal fase-tierra = 230 V en sistemas 400/230 V
- Ia = corriente que provoca la desconexión automática en el tiempo t exigido (A)

Para circuitos terminales con MCB tipo C de 16 A, Ia = 10 × In = 160 A, por lo que Zs máx = 230/160 = **1,44 Ω**.

Para MCB tipo B de 16 A, Ia = 5 × In = 80 A, Zs máx = 230/80 = **2,88 Ω**.

La impedancia del bucle Zs se descompone aproximadamente como:
Zs ≈ Ze + R1 + Rpe

Donde:
- Ze = impedancia de red desde el transformador hasta el cuadro general (medida o estimada, típicamente 0,05–0,35 Ω en instalaciones en España según potencia del transformador)
- R1 = resistencia del conductor de fase
- Rpe = resistencia del conductor de protección

La verificación de Rpe tiene por objeto confirmar que Rpe es lo suficientemente baja como para que Zs ≤ Zs_máx.

---

## Instrumentación: requisitos IEC 61557-4

Los equipos de medida para la verificación de continuidad de conductores de protección deben cumplir IEC 61557-4 (Equipos de medida de resistencia de continuidad de los conductores de protección, enlace equipotencial y otros conductores de igualación de potencial).

Requisitos mínimos según IEC 61557-4:
- Tensión en circuito abierto (Voc): entre 4 V y 24 V (CC o CA)
- Corriente de ensayo mínima: **0,2 A** con la resistencia más elevada del rango de medida
- Incertidumbre: ± (5 % de la lectura + 1 dígito)

La corriente de 0,2 A es el umbral mínimo para detectar contactos de alta resistencia (oxidación, apriete deficiente, terminales deteriorados). Un telurómetro o puente Wheatstone convencional no es adecuado para esta medida porque su corriente de ensayo es muy inferior.

Los multímetros de categoría CAT III pueden medir continuidad, pero la mayoría utilizan corrientes de ensayo inferiores a 0,2 A y no satisfacen IEC 61557-4. Para la verificación reglamentaria se requieren verificadores de instalaciones específicos (p.ej. Fluke 1664 FC, Chauvin Arnoux CA6136, Megger MFT1741) que sí cumplen la norma de ensayo.

---

## Métodos de medida

### Método de caída de tensión (método directo)

Es el método normalizado en IEC 61557-4. El instrumento inyecta una corriente conocida (≥ 0,2 A) entre el terminal de entrada y el punto de prueba, y mide la caída de tensión en el conductor bajo ensayo.

**Rpe = V / I**

La corriente de ensayo debe fluir íntegramente por el conductor PE bajo prueba, no por caminos paralelos. Para ello es imprescindible:

1. Desconectar o aislar el neutro y el PE del resto del sistema antes de la medida
2. Medir desde el borne de tierra del cuadro general hasta el borne de tierra de cada receptor, con conexión kelvin (cuatro hilos) para secciones ≤ 2,5 mm² donde la resistencia del cable de medida es comparable a la del conductor

**Conexión Kelvin de 4 hilos:** Se usa cuando Rpe ≤ 1 Ω (secciones grandes o longitudes cortas). Se aplican dos terminales de corriente y dos de tensión; el instrumento cancela la resistencia de los cables de medida.

**Conexión de 2 hilos con nulificación (zeroing):** Se usa para Rpe > 1 Ω. El instrumento mide primero la resistencia del cable de medida con sus terminales cortocircuitados y la sustrae de la medida total.

### Consideración sobre el PEN

En instalaciones TN-C, el conductor PEN actúa simultáneamente como PE y como neutro. Durante la medida, el PEN lleva corriente de desequilibrio de la instalación, lo que superpone una tensión a la caída producida por la corriente de ensayo. Para evitar errores, la medida de continuidad del PEN debe realizarse con la instalación sin carga o preferentemente fuera de servicio.

---

## Valores de referencia de Rpe por sección y longitud

La UNE-HD 60364-6:2017 incluye una tabla informativa (Tabla F.1 del Anexo F) con la resistencia esperada por metro de conductor de cobre a 20 °C, derivada de IEC 60228. Los valores que se muestran a continuación son calculados a partir de la resistividad del cobre (ρ = 17,24 mΩ·mm²/m a 20 °C), coherentes con los datos de GElectrical (implementación IEC):

| Sección conductor Cu (mm²) | R20 (mΩ/m) | R70 (mΩ/m)* | Rpe a 20 m (mΩ) | Rpe a 50 m (mΩ) | Rpe a 100 m (mΩ) |
|----------------------------|------------|-------------|-----------------|-----------------|------------------|
| 1,5                        | 11,49      | 13,75       | 229,8           | 574,5           | 1149             |
| 2,5                        | 6,90       | 8,25        | 138,0           | 345,0           | 690              |
| 4                          | 4,31       | 5,16        | 86,2            | 215,5           | 431              |
| 6                          | 2,87       | 3,43        | 57,4            | 143,5           | 287              |
| 10                         | 1,72       | 2,06        | 34,4            | 86,0            | 172              |
| 16                         | 1,08       | 1,29        | 21,6            | 54,0            | 108              |
| 25                         | 0,69       | 0,83        | 13,8            | 34,5            | 69               |
| 35                         | 0,49       | 0,59        | 9,8             | 24,5            | 49               |

*R70 = resistencia a 70 °C: R70 = R20 × [1 + 0,00393 × (70 − 20)] = R20 × 1,197

La medida se realiza a temperatura ambiente (≈ 20 °C), por lo que la columna R20 es la referencia para la comprobación de continuidad.

**Criterio práctico:** si la medida obtenida en campo supera en más de un 20–30 % el valor teórico a 20 °C para la sección y longitud declaradas, debe investigarse la causa (empalme de alta resistencia, sección real inferior a la declarada, corrosión en terminales, continuidad real del conductor menor que la longitud de ruta).

---

## Criterios de aceptación y toma de decisión

La IEC 60364-6 no fija un límite absoluto de Rpe. El criterio de aceptación es indirecto: la medida de Rpe contribuye a verificar que se cumple la condición de desconexión automática.

### Procedimiento de evaluación en obra

**Paso 1 — Verificación de continuidad pura (61.3.2):**
Medir Rpe con instrumento IEC 61557-4. Comparar con el valor teórico de la tabla. Si la desviación es > 30 %, investigar antes de continuar.

**Paso 2 — Medida de Zs (61.3.6):**
Medir la impedancia del bucle de falta con el instrumento adecuado (IEC 61557-3). Este paso confirma el criterio completo de desconexión automática.

**Paso 3 — Verificación del criterio:**
Comprobar que Zs medido ≤ Zs_máx según el dispositivo de protección del circuito:

| Dispositivo | Calibre (A) | Curva / Tipo | Ia (A) | Zs_máx (Ω) a 230 V |
|-------------|-------------|-------------|--------|---------------------|
| MCB         | 10          | B           | 50     | 4,60                |
| MCB         | 16          | B           | 80     | 2,88                |
| MCB         | 16          | C           | 160    | 1,44                |
| MCB         | 20          | C           | 200    | 1,15                |
| MCB         | 25          | C           | 250    | 0,92                |
| MCB         | 32          | C           | 320    | 0,72                |
| RCD 30 mA   | —           | —           | —      | Zs ≤ UL/IΔn = 50/0,03 = **1667 Ω** |

Cuando el circuito está protegido únicamente por RCD de 30 mA, el criterio de impedancia es extremadamente permisivo (1667 Ω), pero el RCD no sustituye al PE: el PE es necesario para limitar la tensión de contacto durante el tiempo de respuesta del RCD (típicamente 20–300 ms según tipo AC/A/F/B).

### Verificación de zonas equipotenciales suplementarias

ITC-BT-27 (locales con bañera o ducha) y ITC-BT-38 (quirófanos) exigen conexión equipotencial local. La UNE-HD 60364-6 indica en su apartado 61.3.2 que, para estas zonas, la resistencia de las conexiones equipotenciales debe ser:

**R ≤ 50 V / IΔn**

Para RCD de 30 mA: R ≤ 50 / 0,030 = **1667 Ω** (criterio de tensión de contacto en caso de fallo en zona equipotencial)

Para locales médicos de Grupo 2 (IEC 60364-7-710), la tensión de contacto límite se reduce a UL = 25 V y la corriente de ensayo de los transformadores de aislamiento es 10 mA, lo que da: R ≤ 25 / 0,010 = **2500 Ω** para la impedancia de bucle del sistema IT médico.

---

## Frecuencia de verificación según REBT

La ITC-BT-05 (verificaciones e inspecciones) y la ITC-BT-18 establecen la periodicidad de las verificaciones de puesta a tierra:

| Tipo de instalación                        | Período             | Referencia       |
|--------------------------------------------|---------------------|------------------|
| Locales con riesgo de incendio o explosión | 1 año               | ITC-BT-29        |
| Locales mojados                            | 2 años              | ITC-BT-30        |
| Piscinas y fuentes                         | 2 años              | ITC-BT-31        |
| Instalaciones industriales (Cat. I)        | 2 años              | ITC-BT-05        |
| Instalaciones domésticas                   | 5 años              | ITC-BT-05        |
| Cambio de titularidad o reforma relevante  | Verificación inicial | IEC 60364-6:2016 |

La verificación inicial (antes de la puesta en servicio) es obligatoria para cualquier instalación nueva o ampliación. El instalador habilitado debe emitir el boletín de instalación eléctrica (BIE) que certifica el cumplimiento, acompañado del protocolo de medidas.

---

## Conclusión

La verificación de continuidad del conductor PE no es una comprobación de resistencia por sí misma: es el primer eslabón en la cadena de verificación de la desconexión automática. Los pasos son: medir Rpe con instrumento IEC 61557-4 y corriente ≥ 0,2 A; comparar con el valor teórico de la sección declarada; medir Zs del bucle con IEC 61557-3; confirmar Zs ≤ Uo/Ia para el dispositivo de protección del circuito.

Un valor de Rpe coherente con la sección y longitud no garantiza por sí solo el cumplimiento: hay que cerrar el bucle comprobando Zs. Un valor de Rpe anormalmente alto (> 30 % del teórico) es señal de empalme fallido, terminal corroído, sección reducida o discontinuidad real que debe localizarse y corregirse antes de poner la instalación en servicio.
