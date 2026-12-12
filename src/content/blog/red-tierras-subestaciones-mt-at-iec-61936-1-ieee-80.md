---
title: "Red de tierras en subestaciones MT/AT según IEC 61936-1"
description: "Diseño de malla de tierra en subestaciones MT/AT: cálculo de tensiones de paso, contacto y GPR según IEC 61936-1 e IEEE 80. Sección mínima de conductor y criterios de verificación en obra."
pubDate: 2026-12-12
keywords: ["red tierras subestacion MT", "IEC 61936-1 diseño malla tierra", "tensiones paso contacto subestacion", "GPR ground potential rise"]
author: "Editor"
---

## Función de la malla de tierra y marco normativo

La red de tierras de una subestación MT/AT cumple una doble función: limitar las tensiones de toque y paso durante una falta a tierra hasta valores fisiológicamente tolerables para las personas, y proporcionar un camino de baja impedancia para la corriente de falta que garantice la actuación selectiva de las protecciones.

La norma de referencia en Europa es **IEC 61936-1 (UNE-EN 61936-1)** *Power installations exceeding 1 kV a.c. — Part 1: Common rules*, que en su sección 10 establece los criterios de diseño de la malla. En el contexto anglosajón la guía equivalente es **IEEE 80-2013** *Guide for Safety in AC Substation Grounding*, cuyo método de cálculo es también ampliamente utilizado como referencia de ingeniería en España.

La premisa fundamental es que la **tensión de toque admisible** (UTp) y la **tensión de paso admisible** (UStep) dependen de la resistividad del revestimiento superficial del terreno y del tiempo de actuación de la protección. IEC 61936-1 §10.3.2 da las fórmulas para cuerpo humano de 70 kg:

**Tensión de toque admisible:**

> UTp = (1 000 + 1,5 · ρs) · 0,116 / √tf &nbsp;&nbsp;[V]

**Tensión de paso admisible:**

> UStep = (1 000 + 6 · ρs) · 0,116 / √tf &nbsp;&nbsp;[V]

Donde ρs es la resistividad superficial del revestimiento (Ω·m) y tf el tiempo de falta total en segundos (desde inicio de falta hasta extinción del arco).

**Ejemplo numérico:** Subestación con grava de granito (ρs = 3 000 Ω·m), protección de distancia con tiempo total tf = 0,5 s:

- UTp = (1 000 + 1,5 × 3 000) × 0,116 / √0,5 = 5 500 × 0,164 = **902 V**
- UStep = (1 000 + 6 × 3 000) × 0,116 / √0,5 = 19 000 × 0,164 = **3 116 V**

La capa de grava de granito aumenta UTp en un factor ≈3,5 respecto al suelo desnudo (ρs = 0 Ω·m), que solo admitiría 164 V de toque. Este efecto es la razón técnica de la obligatoriedad de la capa de granito compactado de al menos 15 cm según IEC 61936-1 §10.3.1.

## Corriente de falta a tierra e elevación de potencial GPR

El primer paso del dimensionado es calcular la corriente que circula por la malla durante la falta más severa, denominada **Ig**. Para redes con neutro rígidamente puesto a tierra (sistema TN-S o TN-C), Ig puede alcanzar varios kiloamperios en instalaciones de alta tensión.

Para una subestación MT 20/0,4 kV con transformador de 630 kVA (datos IEC 60076 — GElectrical: sn = 0,63 MVA, vn_hv = 20 kV, vn_lv = 0,4 kV, vk_percent = 6 %, vkr_percent = 1,206 %), la corriente de cortocircuito trifásico en bornes MT es:

> Icc3 = Sn / (√3 · Vn,HV · uk) = 630 000 / (1,732 × 20 000 × 0,06) ≈ **303 A**

Para falta monofásica a tierra en redes 20 kV con neutro directamente puesto a tierra, la corriente puede ser 1,05–1,2 × Icc3, llegando a **Ig ≈ 320–360 A** en este ejemplo.

En la distribución peninsular española, las redes de 20 kV operan típicamente con neutro aislado o compensado (bobina Petersen), con lo que Ig se limita a la **corriente capacitiva de tierra del alimentador**, entre 20 y 200 A según la longitud de la red. En subestaciones de alta tensión 110–220 kV con neutro rígidamente aterrizado, las corrientes de falta a tierra oscilan entre 10 y 40 kA, determinando el diseño dominante de la malla.

La **Elevación de Potencial de Tierra** (GPR, *Ground Potential Rise*) es:

> GPR = Ig · Re

Donde Re es la resistencia de la malla a tierra en ohmios. Según IEC 61936-1 §10.3.4: si GPR < UTp, la malla es segura sin análisis adicional de tensiones de toque y paso. Si GPR ≥ UTp, se requiere verificar las tensiones reales de malla mediante software de elementos finitos o las fórmulas de Schwarz.

## Dimensionado del conductor de la malla de tierra

La sección mínima del conductor de tierra desnudo (cobre recocido, enterrado directamente en el terreno) se calcula por el **criterio térmico adiabático** de IEC 61936-1 §10.4.2, que remite a IEC 60949:

> Smin = Ig · √tf / K &nbsp;&nbsp;[mm²]

El coeficiente K depende del material del conductor y de las temperaturas inicial y máxima admisible:

| Material | θi (°C) | θmax (°C) | K |
|---|---|---|---|
| Cobre desnudo | 20 | 300 | 226 |
| Cobre desnudo | 20 | 450 | 258 |
| Acero galvanizado | 20 | 300 | 80 |
| Aluminio desnudo | 20 | 300 | 148 |

**Ejemplo para subestación AT 110 kV:** Ig = 10 kA, tf = 0,5 s, cobre desnudo (K = 226):

> Smin = 10 000 · √0,5 / 226 = 10 000 · 0,707 / 226 ≈ **31 mm²**

La sección mínima normalizada a usar es **50 mm²** de cobre desnudo, ya que IEC 61936-1 §10.4.2 establece un mínimo absoluto de 25 mm² para cobre y 50 mm² para acero, independientemente del resultado del cálculo térmico. En la práctica, subestaciones MT suelen ejecutarse con **70 mm² Cu** y subestaciones AT 110–220 kV con **120–185 mm² Cu** para garantizar robustez mecánica y resistencia a la corrosión a largo plazo.

## Resistencia de la malla: fórmula de Laurent-Niemann y GPR

La resistencia Re de la malla de tierra se calcula con las fórmulas analíticas de **Schwarz** o mediante software de campo (ETAP, CYMGRD, EDSA). Para estimación en proyecto, la fórmula de **Laurent-Niemann** (válida para mallas rectangulares con conductores paralelos uniformemente distribuidos) es:

> Re ≈ ρ / (4·r) + ρ / LT

Donde: ρ = resistividad del terreno (Ω·m), r = radio equivalente de la malla (m) = √(A/π), LT = longitud total de conductor de la malla (m).

**Ejemplo de dimensionado:** Subestación industrial 20 kV, superficie de malla 25 × 25 m, conductores cada 5 m (6 filas × 6 columnas):

- A = 625 m², r = √(625/π) = 14,1 m
- LT = 6 × 25 m + 6 × 25 m = 300 m
- Resistividad terreno medida: ρ = 100 Ω·m (arcilla húmeda, método Wenner según IEC 61557-4)

> Re = 100 / (4 × 14,1) + 100 / 300 = 1,77 + 0,33 = **2,10 Ω**

Con Ig = 300 A: **GPR = 300 × 2,10 = 630 V**

Como GPR = 630 V < UTp = 902 V, la malla cumple IEC 61936-1 sin necesidad de análisis adicional de tensiones de malla.

Si se aumenta la corriente de falta a 2 000 A (red con mayor potencia de cortocircuito): GPR = 2 000 × 2,10 = 4 200 V > 902 V → se debe verificar la tensión de toque real, posiblemente instalando electrodos verticales o aumentando la densidad de la malla.

## Criterios de selección y verificación en obra

| Parámetro | Criterio IEC 61936-1 | Verificación en obra |
|---|---|---|
| GPR < UTp | Malla directamente válida | Medida Re (IEC 61557-5) |
| GPR ≥ UTp | Calcular tensiones reales con software FEM | Comparar Vtoque_real < UTp en todos los puntos |
| Sección conductor Cu | ≥ Smin + mínimo 50 mm² | Medida R continua (IEC 60364-6, §6.4.3) |
| Profundidad enterramiento | ≥ 0,5 m (§10.4.1) | Inspección topográfica durante ejecución |
| Revestimiento superficie | Capa grava/granito ≥ 15 cm, ρs medida | Medida resistividad superficial o valor de tabla |
| Tiempo de falta tf | ≤ tiempo declarado en ajuste de protecciones | Verificación coordinación de protecciones |
| Conexiones de equipos | R conexión < 0,1 Ω, sección ≥ 50 mm² Cu | Medida con corriente ≥ 100 A (§10.5) |

**Lógica de decisión en proyecto:**

1. **Medir ρ del terreno** con telurómetro mediante método Wenner (IEC 61557-4) antes de proyectar. No usar valores de tabla sin medición previa: la variación entre suelos puede ser de un factor 100.
2. **Obtener Ig** de la distribuidora (corriente de falta declarada en el punto de conexión) o calcularla desde la impedancia del sistema aguas arriba.
3. **Calcular Re** con Laurent-Niemann o software. Verificar que Re garantice GPR < UTp o planificar análisis de tensiones de malla.
4. **Dimensionar sección** con criterio adiabático IEC 60949, aplicando los mínimos absolutos de IEC 61936-1.
5. **Ensayo post-instalación**: medir Re con método de caída de potencial según IEC 61557-5. La desviación entre Re_medida y Re_proyecto no debe superar ±20 %; si supera, revisar conexiones y continuidad del mallado.
6. **Documentar**: el proyecto de puesta a tierra debe incluir el plano de la malla, sección del conductor, profundidad de enterramiento, electrodos verticales si los hubiere, y el cálculo firmado por el ingeniero responsable, según exige IEC 61936-1 §10.6 y el REBT ITC-BT-18 para subestaciones BT asociadas.

## Conclusión

El diseño de la malla de tierra de una subestación requiere cuatro pasos cuantificados: medir ρ del terreno, determinar Ig del sistema, calcular Re y GPR, y verificar frente a UTp según IEC 61936-1 con los valores reales de tf y ρs. La capa de grava de granito no es un detalle constructivo: multiplica por 3–5 el UTp admisible y es el primer recurso de diseño cuando GPR resulta próximo al límite. El conductor mínimo de 50 mm² Cu no es arbitrario, sino el resultado del criterio adiabático de IEC 60949 para tiempos de falta típicos en instalaciones MT. Cualquier proyecto que omita la medición de ρ antes del diseño incumple IEC 61936-1 §10.3.3 y compromete la seguridad de las personas que operan en la subestación.
