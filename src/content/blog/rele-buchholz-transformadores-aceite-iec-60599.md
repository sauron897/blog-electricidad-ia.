---
title: "Relé de Buchholz en transformadores de aceite según IEC 60599"
description: "Principio de funcionamiento, gases disueltos DGA, ratios de diagnóstico IEC 60599:2022 y ajuste del relé Buchholz para protección de transformadores en aceite."
pubDate: 2026-12-05
keywords: ["relé Buchholz transformador aceite", "IEC 60599 gases disueltos DGA", "diagnóstico transformador gases", "protección transformador aceite IEC 60076"]
author: "Editor"
---

## Principio de operación del relé Buchholz

El relé de Buchholz es el sistema de protección primaria de transformadores de potencia impregnados en aceite mineral con depósito conservador. Fue patentado por Max Buchholz en 1921 y actualmente su diseño responde a la norma **DIN EN 50216-2** (antiguamente IEC 50216). Se instala en la tubería de conexión entre la cuba principal del transformador y el depósito conservador.

El dispositivo incorpora dos elementos sensores independientes:

- **Flotador superior (alarma)**: reacciona ante la acumulación de gas en la parte alta de la carcasa del relé. Cuando los gases generados por una falla interna incipiente ascienden desde la cuba hacia el conservador, quedan atrapados en la cámara del relé. Al alcanzar un volumen de entre **100 y 300 mL** (ajustable según fabricante), el flotador activa el contacto de alarma.

- **Flotador inferior (disparo)**: responde a la desviación brusca del flujo de aceite provocada por una falla severa. Una falla interna violenta genera una onda de presión que impulsa el aceite hacia el conservador a velocidades superiores a **0,5–1,5 m/s**. Esta corriente acciona el deflector del flotador inferior, abriendo el disyuntor principal del transformador.

Este funcionamiento diferenciado permite distinguir entre fallas incipientes (gas lento, solo alarma) y fallas catastróficas (flujo súbito, disparo inmediato), lo que es esencial en transformadores de **0,25 MVA a más de 100 MVA** según el rango normalizado IEC 60076-1.

## Gases disueltos y diagnóstico DGA según IEC 60599:2022

La norma **IEC 60599:2022** (*Mineral oil-filled electrical equipment in service — Guide to the interpretation of dissolved and free gases analysis*) es la referencia técnica para el análisis de gases disueltos (DGA) en aceite. Es complementaria al relé Buchholz: mientras este dispara o alarma ante la presencia física de gas, el DGA laboratorial o en línea identifica qué tipo de falla interna está generando esos gases.

Los gases de diagnóstico son los denominados **gases clave** (*key gases*):

| Gas | Símbolo | Origen principal |
|-----|---------|-----------------|
| Hidrógeno | H₂ | Descargas parciales, cortocircuito en aceite |
| Metano | CH₄ | Sobrecalentamiento leve del aceite |
| Etano | C₂H₆ | Sobrecalentamiento moderado (<150 °C) |
| Etileno | C₂H₄ | Sobrecalentamiento severo (150–500 °C) |
| Acetileno | C₂H₂ | Arco eléctrico (>700 °C) |
| Monóxido de carbono | CO | Degradación de celulosa (<300 °C) |
| Dióxido de carbono | CO₂ | Degradación de celulosa (normal-acelerada) |
| Oxígeno | O₂ | Envejecimiento del aceite, entrada de aire |

La presencia de **acetileno (C₂H₂)** es siempre indicadora de arco eléctrico. Incluso concentraciones bajas (>35 ppm en aceite sin historial previo) requieren investigación inmediata, ya que implican temperaturas superiores a 700 °C en algún punto de la bobina o conexión interna.

### Umbrales de acción según IEC 60599:2022

IEC 60599:2022 introduce concentraciones de referencia basadas en percentiles de población (90.º percentil de transformadores en servicio sin historial de fallas):

| Gas | Umbral de Atención (ppm) | Umbral de Acción (ppm) |
|-----|--------------------------|------------------------|
| H₂ | 150 | 400 |
| CH₄ | 130 | 400 |
| C₂H₆ | 90 | 200 |
| C₂H₄ | 90 | 200 |
| C₂H₂ | 35 | 100 |
| CO | 1 400 | 4 500 |
| CO₂ | 13 000 | 30 000 |

Estos umbrales se aplican sobre la **tasa de generación de gases** (ppm/día o ppm/mes) y no únicamente sobre concentraciones absolutas. Un transformador que duplica su contenido de H₂ en 48 horas exige intervención, aunque la concentración absoluta no supere el umbral de acción.

## Ratios de diagnóstico IEC 60599:2022 y Triángulo de Duval

El método de ratios de la IEC 60599:2022 utiliza tres cocientes para clasificar el tipo de falla interna:

| Ratio | Código 0 | Código 1 | Código 2 |
|-------|---------|---------|---------|
| **R1 = C₂H₂ / C₂H₄** | <0,1 | 0,1–3 | >3 |
| **R2 = CH₄ / H₂** | <0,1 | 0,1–1 | >1 |
| **R3 = C₂H₄ / C₂H₆** | <1 | 1–3 | >3 |

La combinación de códigos identifica el tipo de falla:

| Código R1-R2-R3 | Diagnóstico |
|-----------------|-------------|
| 0-0-0 | Sin falla significativa |
| 0-1-0 | Descarga parcial (PD) en aceite |
| 1-1-2 | Arco de baja energía con PD |
| 2-0-2 | Arco de alta energía |
| 0-2-1 | Sobrecalentamiento leve (90–150 °C) |
| 0-2-2 | Sobrecalentamiento medio (150–300 °C) |
| 0-2-3 | Sobrecalentamiento severo (>300 °C) |

El **Triángulo de Duval** es el complemento gráfico normalizado en IEC 60599:2022. Representa los porcentajes relativos de CH₄, C₂H₄ y C₂H₂ en un diagrama ternario dividido en zonas: PD (descargas parciales), D1 (arco de baja energía), D2 (arco de alta energía), T1 (<300 °C), T2 (300–700 °C) y T3 (>700 °C). Es especialmente útil cuando el método de ratios produce resultados contradictorios.

La relación **CO/CO₂** también es diagnóstica: un ratio CO/CO₂ superior a 0,1 indica degradación activa de la celulosa del aislamiento sólido (papel kraft o Nomex), lo que implica daño irreversible en los devanados.

## Ajuste del relé Buchholz: parámetros operativos

La puesta en servicio del relé Buchholz en campo requiere la verificación y ajuste de los siguientes parámetros:

**Volumen de alarma**: ajustable típicamente entre 100 y 400 mL según el volumen de aceite del transformador. Para transformadores de distribución (250–630 kVA, 10–20/0,4 kV), el ajuste estándar es **150–200 mL**. Para transformadores de potencia de 25–63 MVA en 110 kV, se usa 200–300 mL.

**Velocidad de disparo por flujo**: el deflector inferior se calibra para actuar entre **0,6 y 1,5 m/s**. Los valores más bajos aplican a transformadores pequeños donde una falla severa produce menor sobrepresión. Los valores superiores evitan disparos por operaciones de conmutación de cambiadores de tomas bajo carga (OLTC).

**Verificación funcional**: según IEC 60214-2 (*On-load tap-changers — Part 2: Application guide*) y los procedimientos del fabricante, el relé debe verificarse con:
- Inyección de gas por la válvula de cebado (mínimo anual)
- Prueba de flujo hidráulico del deflector (cada 5 años)
- Comprobación de continuidad de contactos con multímetro

**Extracción de gas para análisis**: la válvula de purga superior del relé permite extraer una muestra del gas acumulado. El análisis cromatográfico de esta muestra en laboratorio (método IEC 60567) identifica qué gases han generado la alarma, dirigiendo el diagnóstico antes de decidir si el transformador vuelve a servicio o requiere apertura.

## Criterios de selección e instalación en obra

La selección del relé Buchholz se rige por los siguientes parámetros de ingeniería:

**Diámetro de tubería**: el relé debe coincidir con el diámetro nominal de la tubería de conservador. Los diámetros normalizados van de DN50 a DN150 (transformadores hasta 10 MVA). Para unidades de mayor potencia puede ser necesario DN200 o superior. La tubería debe instalarse con una pendiente de **2–5° en sentido ascendente hacia el conservador** para garantizar el correcto drenaje del aceite y la acumulación de gas en la cámara del relé.

**Temperatura de operación**: el aceite mineral en servicio puede alcanzar 90–105 °C en el punto de toma. El relé debe estar cualificado para operar entre **-40 °C y +100 °C**.

**Protección mecánica**: mínimo **IP55** (IEC 60529) para instalación en intemperie. Los contactos de alarma y disparo deben soportar tensiones de hasta 250 V CC/CA para su integración en el sistema de protección y control (IED de protección del transformador, función **ANSI 63 — Buchholz relay**).

**Compatibilidad con OLTC**: si el transformador tiene cambiador de tomas bajo carga incorporado en la misma cuba o con compartimento propio comunicado, el OLTC requiere un relé Buchholz independiente, ya que sus fluctuaciones de aceite pueden activar falsas alarmas en el relé del transformador principal.

**Integración con DGA en línea**: los monitores DGA continuos (Hydran, Serveron, Kelman) se instalan típicamente en la misma canalización que el relé Buchholz o en un ramal paralelo. IEC 60599:2022 y IEEE C57.104-2019 recomiendan que las indicaciones del monitor en línea se confirmen siempre con una muestra laboratorial antes de tomar decisiones de operación.

## Conclusión

El relé Buchholz sigue siendo la protección primaria más eficaz para transformadores en aceite porque actúa sobre la causa física de cualquier falla interna: la generación de gas o el flujo de aceite. Su correcta puesta en servicio exige verificar el volumen de alarma y la velocidad de disparo según el tamaño del transformador (IEC 60076), instalar la tubería con inclinación adecuada y disponer de un protocolo de análisis cromatográfico según IEC 60599:2022 para interpretar cualquier alarma. Ante una alarma de gas, nunca se debe reintroducir el transformador en servicio sin analizar la muestra: el diagnóstico de los ratios C₂H₂/C₂H₄ y CH₄/H₂ determina si el equipo está en condición de seguir operando o si requiere apertura y reparación.
