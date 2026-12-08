---
title: "Descargas parciales MT/AT en cables y transformadores: IEC 60270"
description: "Medición y diagnóstico de descargas parciales según IEC 60270: métodos convencionales y en línea para cables XLPE MT y transformadores de distribución. Criterios de aceptación y selección."
pubDate: 2026-12-08
keywords: ["descargas parciales IEC 60270", "diagnóstico cables MT XLPE", "PDIV PDEV cable media tensión", "HFCT cable media tensión", "ensayo dieléctrico transformador IEC 60076"]
author: "Editor"
---

## Qué son las descargas parciales y por qué degradan el aislamiento

Una descarga parcial (DP) es una descarga eléctrica localizada que cortocircuita únicamente una parte del aislamiento sin llegar a perforar el dieléctrico en su totalidad. Se produce en cavidades gaseosas, impurezas o discontinuidades del aislante donde la resistencia dieléctrica del gas es inferior a la del material aislante circundante. Cuando el campo eléctrico local supera la rigidez dieléctrica del gas (≈ 3 kV/mm para aire seco a presión atmosférica), se inicia una micro-avalancha de electrones: la descarga.

El daño no es instantáneo, sino acumulativo: cada pulso erosiona el material aislante mediante bombardeo electrónico, ozonización y producción de ácido nítrico en presencia de humedad. En un cable XLPE de 15 kV, cavidades de apenas 50 µm de diámetro pueden generar DP a tensiones de servicio normales si el campo eléctrico local concentrado supera los 10–15 kV/mm. Con el tiempo —años o décadas según la severidad— los árboles eléctricos progresan hasta la perforación del aislamiento.

La capacidad de los cables de MT es relevante para las DP: según la base de datos GElectrical (IEC/UNE-HD 60364-5-52), los cables XLPE de 15 kV tienen capacidades del orden de 110–330 nF/km dependiendo de sección. Esta capacitancia distribuida determina la carga eléctrica almacenada que se libera durante una DP y que el sistema de medida debe detectar.

## Medición convencional según IEC 60270: circuito, magnitudes y procedimiento

La norma **IEC 60270:2000+AMD1:2015** define el método normalizado de medición de descargas parciales fuera de línea (*off-line*). El principio es detectar los transitorios de corriente generados por cada DP mediante un circuito de acoplamiento calibrado.

**Circuito básico según IEC 60270:**
- Fuente de alta tensión de ensayo (*U_t*)
- Impedancia de bloqueo (*Z_m*): limita la señal HF hacia la fuente
- Condensador de acoplamiento (*C_k*): proporciona el camino de baja impedancia para los pulsos HF
- Impedancia de medida (*Z*): generalmente 50–1000 Ω, donde se toma la señal
- Sistema de detección con ancho de banda 30 kHz–1 MHz (medida convencional)

Las magnitudes que define la norma:
- **Carga aparente q**: expresada en picocoulombios (pC). Es la carga que, inyectada en los bornes del objeto de ensayo, produce la misma lectura que la DP real. Es la magnitud principal del ensayo.
- **PDIV** (*Partial Discharge Inception Voltage*): tensión a la que se inician DP repetitivas al aumentar la tensión desde cero. Para cables de 15 kV, el PDIV debe ser superior a 2·U₀ = 2 × 8,7 kV = 17,4 kV.
- **PDEV** (*Partial Discharge Extinction Voltage*): tensión a la que cesan las DP repetitivas al reducir la tensión desde un nivel superior. Siempre PDEV ≤ PDIV.
- **Nivel de DP en servicio**: evaluado a la tensión de ensayo *U_m/√3* o a 1,5·U₀, según la norma del equipo.

**Procedimiento tipo para cable XLPE 15 kV (IEC 60502-2):**
1. Conectar el sistema de medida en uno de los extremos; terminar el otro extremo con condensador de acoplamiento o poner a tierra.
2. Elevar la tensión a 2·U₀ (17,4 kV) durante 10 minutos — fase de acondicionamiento.
3. Reducir a tensión de ensayo (1,5·U₀ = 13 kV) y registrar q durante 60 s.
4. Criterio de aceptación (IEC 60502-2 cláusula 18.3): **q < 10 pC** a U₀ y **ausencia de DP** a tensión de ensayo para cable nuevo de fábrica.

## Métodos en línea para diagnóstico en servicio: HFCT, TEV y UHF

La medida convencional IEC 60270 requiere desconectar el equipo, lo que no siempre es viable en instalaciones en operación. Los métodos en línea (*on-line*) permiten evaluar el estado del aislamiento durante el servicio normal.

| Método | Rango de frecuencia | Sensor | Equipo típico | Aplicación principal |
|---|---|---|---|---|
| HFCT | 100 kHz – 50 MHz | Toroide de ferritas sobre tierra de apantallamiento | Portátil, con osciloscopio HF | Cables MT, empalmes, terminales |
| TEV (*Transient Earth Voltage*) | 3 – 100 MHz | Sensor capacitivo sobre brida metálica | Pistola TEV | Cuadros MT, celdas |
| UHF | 300 MHz – 1,5 GHz | Antena directiva o sensor dieléctrico embebido | Receptor UHF + software | Transformadores, GIS |
| Ultrasonido aéreo | 20 – 100 kHz | Micrófono direccional | Detector US portátil | Conexiones, terminales externas |

**HFCT en cables**: el sensor toroidal se coloca alrededor del conductor de tierra del apantallamiento del cable (conexión bonding). Captura los pulsos de corriente HF que viajan por la pantalla en sentido opuesto a la DP. La localización del defecto utiliza la diferencia temporal (TDR) entre los pulsos captados en ambos extremos: si la velocidad de propagación en el cable XLPE es ≈ 170 m/µs, una diferencia de 1 µs sitúa el defecto a 85 m de un extremo.

**UHF en transformadores**: los transformadores de distribución con cuba de aceite pueden equiparse con sensores UHF embebidos en ventanas dieléctricas de la cuba. La resolución en amplitud de este método no cumple la calibración IEC 60270 (no da pC directamente), pero la correlación con análisis de gases disueltos (DGA según IEC 60599) lo hace un método robusto de diagnóstico de tendencia.

## Descargas parciales en transformadores MT/BT: IEC 60076-3 y DGA

Para transformadores de distribución (0,25 – 0,63 MVA, 10/0,4 kV ó 20/0,4 kV), **IEC 60076-3** (Niveles de aislamiento) define el ensayo de DP como parte del ensayo de tipo. El nivel máximo aceptable es **10 pC** medido a 1,5·Um/√3 durante 30 minutos en ensayo de tipo, y **100 pC** en ensayo de rutina de fábrica.

En transformadores en servicio, la técnica de **análisis de gases disueltos (DGA, IEC 60599:2022)** es el método de diagnóstico más consolidado. Las DP en aceite producen predominantemente **hidrógeno (H₂)** y pequeñas cantidades de metano (CH₄). La tabla de Duval y los índices de relación IEC 60599 permiten distinguir entre:

| Tipo de fallo | Gases dominantes | Código Duval |
|---|---|---|
| Descargas parciales (DP) | H₂, CH₄ (trazas C₂H₂) | PD |
| Descarga de energía baja | H₂, C₂H₂, C₂H₄ | D1 |
| Descarga de energía alta | H₂, C₂H₂, C₂H₄, C₂H₆ | D2 |
| Térmico < 300 °C | CH₄, C₂H₆ | T1 |
| Térmico 300–700 °C | C₂H₄, CH₄ | T2 |
| Térmico > 700 °C | C₂H₄, C₂H₆ | T3 |

Un nivel de H₂ superior a 100 ppm/año de tasa de generación, con C₂H₂ < 2 ppm, es indicativo de DP activa en el transformador y justifica una medida convencional IEC 60270 fuera de línea para confirmar y cuantificar.

El **relé de Buchholz** (IEC 60599) detecta DP severas que producen burbujas de gas en el aceite: la primera cámara recoge el gas acumulado; la segunda actúa por flujo súbito de aceite (fallo severo). Las DP leves rara vez activan el Buchholz, por lo que DGA o medida UHF son necesarios para diagnóstico temprano.

## Criterios de selección del método de diagnóstico

La elección del método depende del equipo a diagnosticar, la posibilidad de desconexión y el objetivo del ensayo (aceptación, mantenimiento o diagnóstico de fallo):

**Para cables MT XLPE (IEC 60502-2 / IEC 60840):**
- **Cable nuevo o tras reparación**: ensayo convencional IEC 60270 fuera de línea obligatorio. Umbral de aceptación < 10 pC a U₀.
- **Mantenimiento predictivo con cable en servicio**: HFCT + TDR en ambos extremos. Sensibilidad práctica: 50–100 pC a nivel del sensor, equivalente a < 1 nC en el cable a 1 km. Comparar con medidas anteriores (trending).
- **Criterio de alerta**: incremento > 3 dB respecto a la línea base establecida en el primer ensayo, o nivel absoluto > −40 dBm en HFCT con sensor calibrado.

**Para transformadores de distribución:**
- **Transformadores nuevos**: ensayo IEC 60270 de fábrica (IEC 60076-3). Criterio: < 100 pC a 1,5·Um/√3.
- **Transformadores en servicio**: DGA semestral (IEC 60599). Si H₂ > 100 ppm o tasa de generación > 10% anual: inspección UHF en línea y/o medida convencional fuera de línea.
- **Priorización de mantenimiento**: índice de Duval ≥ PD + H₂ creciente + Buchholz con gas → sustitución o reparación planificada en 6–12 meses.

**Para celdas y cuadros MT (GIS, Metal-Clad IEC 62271-200):**
- TEV para inspección rápida en patrulla (detecta DP > 100 pC a través de bridas).
- UHF embebido para monitorización continua en celdas de subestación crítica.
- IEC 60270 fuera de línea para verificación tras incidencia o como ensayo de puesta en servicio.

## Conclusión

El diagnóstico de descargas parciales combina obligatoriamente la medida convencional IEC 60270 en fábrica y puesta en servicio (umbral 10 pC en cable XLPE nuevo, 100 pC en transformador de distribución) con técnicas en línea —HFCT, UHF, DGA— para el seguimiento durante la vida del equipo. La clave en campo es la comparación temporal (*trending*): un nivel absoluto de 500 pC HFCT puede ser aceptable en un cable viejo si lleva años estable; un salto de 200 pC en 3 meses en un cable nuevo es señal de alarma aunque el valor absoluto parezca bajo. La integración de DGA con IEC 60599 y medida de DP convencional según IEC 60076-3 proporciona la información técnica suficiente para decidir entre mantenimiento correctivo inmediato, seguimiento intensificado o sustitución planificada.
