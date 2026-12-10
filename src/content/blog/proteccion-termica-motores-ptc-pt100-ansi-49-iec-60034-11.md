---
title: "Protección térmica de motores: PTC, PT100 y relé ANSI 49 según IEC 60034-11"
description: "Análisis técnico de termistores PTC, PT100 y relé de imagen térmica ANSI 49 para protección de motores eléctricos según IEC 60034-11 e IEC 60947-4-1."
pubDate: 2026-12-10
keywords: ["protección térmica motor eléctrico", "termistor PTC motor", "PT100 devanado motor", "relé imagen térmica ANSI 49", "IEC 60034-11 clase térmica"]
author: "Editor"
---

La sobretemperatura es la causa número uno de fallo prematuro en motores eléctricos de inducción: se estima que un incremento de 10 K por encima de la temperatura nominal de clase reduce la vida útil del aislamiento del devanado a la mitad (regla de Montsinger). Un motor de clase F con aislamiento nominal a 155 °C que opera de forma continua a 165 °C verá su vida útil reducida aproximadamente al 50 %. La protección térmica correcta no es un accesorio optativo: es un criterio de diseño definido por IEC 60034-11 e IEC 60947-4-1.

Este artículo analiza los tres pilares de la protección térmica de motores en instalaciones industriales: termistores PTC embebidos en devanados, sondas PT100/PT1000 de resistencia, y el relé de imagen térmica con función ANSI 49. Para cada uno se detallan los valores numéricos de ajuste, las clases normativas aplicables y los criterios de selección para su aplicación en obra.

## Clases de temperatura según IEC 60034-1 e IEC 60034-11

IEC 60034-1 define las clases de temperatura del aislamiento en función de la temperatura máxima admisible del punto caliente del devanado:

| Clase | T_máx devanado | Sobretemperatura admisible (Tamb=40°C) | Margen punto caliente |
|-------|---------------|----------------------------------------|-----------------------|
| A     | 105 °C        | 60 K                                   | 5 K                   |
| B     | 130 °C        | 80 K                                   | 10 K                  |
| F     | 155 °C        | 105 K                                  | 10 K                  |
| H     | 180 °C        | 125 K                                  | 15 K                  |

La clase B ya es infrecuente en motores IE3 modernos; la clase F es el estándar de facto en gama industrial (0,37–315 kW) y la clase H aparece en motores de alta temperatura ambiente o aplicaciones con arranques frecuentes.

IEC 60034-11 introduce los requisitos de protección contra sobrecargas y sobrecalentamiento: la clase T1 exige que el motor no dispare bajo carga continua a 1,05 × Ib y que dispare en tiempo determinado a 1,2 × Ib, con la constante de tiempo térmica del motor como parámetro de referencia.

## Termistores PTC: conmutación discreta de temperatura

El termistor PTC (Positive Temperature Coefficient) según IEC 60034-11 Anexo A es un elemento semiconductor cuya resistencia aumenta bruscamente cuando supera su temperatura nominal de conmutación T_N. Se embebe directamente en el devanado durante la fabricación, en íntimo contacto térmico con el cobre.

**Valores de resistencia según IEC 60034-11:**
- Por debajo de T_N - 5 K: R < 550 Ω
- En T_N: R ≈ 1 kΩ — umbral de disparo del módulo evaluador
- En T_N + 5 K: R > 1 kΩ, tipicamente 4–10 kΩ
- En T_N + 15 K: R > 100 kΩ — protección adicional por cortocircuito térmico

La temperatura nominal de conmutación T_N se selecciona según la clase de aislamiento:
- Clase B: T_N = 120 °C (10 K de margen sobre 130 °C)
- Clase F: T_N = 145 °C (10 K de margen sobre 155 °C)
- Clase H: T_N = 165 °C (15 K de margen sobre 180 °C)

La instalación estándar es 3 PTC en serie (uno por fase), conectados al módulo evaluador del relé de protección o del arrancador. El módulo inyecta una corriente de prueba de 1–2 mA para medir la resistencia sin calentar los propios termistores. Cuando la resistencia del circuito PTC supera 1,65 kΩ (umbral por defecto IEC 60034-11), el módulo ordena el paro del motor.

**Ventajas e inconvenientes del PTC:**
- Respuesta instantánea cuando el devanado alcanza T_N — no hay retardo integrado
- No proporciona valor de temperatura — solo conmutación binaria (OK / disparo)
- Inmune a condiciones de arranque: no confunde el transitorio de corriente con sobretemperatura real
- No protege contra sobrecalentamiento gradual antes de alcanzar T_N; para eso se necesita el relé de imagen térmica

## Sondas PT100 y PT1000: medida continua de temperatura

La sonda PT100 (IEC 60751) es una resistencia de platino puro con R₀ = 100 Ω a 0 °C, cuya variación sigue la ecuación de Callendar-Van Dusen:

**R(T) = R₀ × [1 + 3,9083 × 10⁻³ × T − 5,775 × 10⁻⁷ × T²]**

Valores de referencia para temperaturas de clase de motor:

| T (°C) | R PT100 (Ω) | R PT1000 (Ω) | Interpretación práctica          |
|--------|-------------|--------------|----------------------------------|
| 0      | 100,00      | 1000,0       | Referencia                       |
| 40     | 115,54      | 1155,4       | Temperatura ambiente máxima      |
| 100    | 138,51      | 1385,1       | Sobrecalentamiento moderado      |
| 130    | 149,83      | 1498,3       | Límite clase B                   |
| 155    | 159,19      | 1591,9       | Límite clase F — trip alarm      |
| 180    | 168,47      | 1684,7       | Límite clase H — trip trip       |

En motores industriales la PT100 se embebe en la ranura del estátor entre bobinas (una por fase en motores > 55 kW; en motores menores suele instalarse solo una o dos). La precisión de clase B según IEC 60751 es ±(0,30 + 0,005 × |T|) °C — a 155 °C, el error máximo es ±1,075 °C, suficiente para las aplicaciones de protección.

**Conexión a 4 hilos:** elimina el error de resistencia de los cables de medida. Para cables de > 20 m o alta precisión, es el único método aceptable. Con 2 hilos y cables de 50 m (0,5 mm² cobre), el error introducido es ≈ 0,34 Ω ≈ 0,87 K — inadmisible en clase F donde el margen es solo 10 K.

## Relé de imagen térmica ANSI 49: modelo matemático y ajuste

El relé de imagen térmica (función ANSI 49) estima la temperatura del devanado a partir de la corriente de línea medida, sin necesidad de sensor físico. El modelo térmico de primer orden integra la energía disipada en el rotor equivalente con una constante de tiempo τ:

**θ(t) = θ_∞ × [1 − e^(−t/τ)] + θ₀ × e^(−t/τ)**

Donde:
- θ_∞ = (I/Ib)² × θ_rated — temperatura estacionaria estimada para la carga I
- θ₀ = estado térmico inicial (temperatura acumulada de arranques previos)
- Ib = corriente base de ajuste = corriente nominal motor × factor de servicio (SF)
- τ = constante de tiempo térmica (parámetro de ajuste, min)

**Parámetros clave de ajuste del ANSI 49:**

*1. Corriente base Ib:* Se ajusta al valor de placa del motor. Para un motor 22 kW/400 V/IE1 (η = 89,9 %, cos φ = 0,85) según GElectrical/IEC 60034:

I_nominal = 22 000 / (√3 × 400 × 0,899 × 0,85) = 22 000 / 529,3 ≈ **41,6 A**

Para un motor equivalente IE3 (η ≈ 92,6 %, cos φ ≈ 0,86):

I_nominal_IE3 = 22 000 / (√3 × 400 × 0,926 × 0,86) ≈ **39,9 A**

*2. Constante de tiempo τ_calent:* Tipicamente 10–45 min para motores de jaula BT, según la masa del estátor. El fabricante la indica en la hoja de datos. Si no está disponible, el relé la puede estimar automáticamente durante los primeros arranques (modo autoajuste en relés modernos como Schneider Sepam o ABB REF615).

*3. Factor de desequilibrio de fases:* El relé ANSI 49 debe corregir la temperatura estimada cuando existe desequilibrio de tensión. Con un 2 % de desequilibrio de tensión, la corriente de secuencia negativa crea pérdidas en el rotor 5–8 veces superiores a las de secuencia positiva. IEC 60034-26 especifica que un desequilibrio de tensión ≥ 1 % exige reducir la carga del motor (factor de derating).

*4. Tiempo de disparo t6x:* El tiempo desde frío en el que el relé 49 debe disparar cuando se aplica 6 × Ib. Para motores de clase 10 (IEC 60947-4-1): 2–10 s. La coordenación correcta exige que t6x del relé ≤ t_admisible del motor (dato de placa o calculado con la curva I²t del fabricante).

## Criterios de selección para obra

| Criterio                       | PTC (IEC 60034-11) | PT100 (IEC 60751)   | ANSI 49 (relé)      |
|--------------------------------|--------------------|---------------------|---------------------|
| Costo de implementación        | Bajo               | Medio-alto          | Bajo (incluido en relé) |
| Sensor embebido requerido      | Sí (en fábrica)    | Sí (en fábrica)     | No                  |
| Valor de temperatura medido    | No (binario)       | Sí (°C con precisión) | Estimado (modelo)  |
| Protección arranques frecuentes| Excelente          | Buena               | Debe ajustarse τ    |
| Respuesta a desequilibrio      | Directa (fase caliente) | Directa          | Requiere función 46 |
| Aplicación recomendada         | Motor estándar < 55 kW | Motor crítico > 55 kW | Cuando no hay sensor |
| Integración SCADA              | Limitada           | Excelente           | Excelente           |
| Normativa de referencia        | IEC 60034-11 Anx A | IEC 60751 / IEC 60034-1 | IEC 60255-8 |

**Lógica de decisión en obra:**

1. Motor estándar < 22 kW con arrancador directo: usar relé bimetálico clase 10 + 3 PTC en serie conectados al módulo PTC del arrancador.
2. Motor crítico > 55 kW o con proceso continuo: PT100 en las tres fases + relé multifunción con ANSI 49, 46 y 51V. La PT100 permite trending de temperatura en SCADA para mantenimiento predictivo.
3. Motor existente sin sensores en devanado (retrofit): relé de imagen térmica ANSI 49 con τ ajustado por ensayo. Complementar con análisis de corriente (MCSA) si se sospecha daño en bobinas.
4. Motor en zona ATEX (IEC 60079-14): obligatorio PTC o PT100 certificado Ex-e; el relé 49 sin sensor no es aceptable según EN 60079-0 para motores grupo II, categoría 2.
5. Motor con VFD: el variador ya incorpora función de imagen térmica interna con modelo I×f; verificar que la constante τ configurada en el VFD coincide con la del motor, y añadir PTC como segunda barrera independiente.

## Ejemplo de ajuste: motor 22 kW IE1, clase F, arranque DOL

Datos GElectrical (IEC 60034): In = 41,6 A, k = 6,5 (factor de arranque DOL), cos φ = 0,85, η = 89,9 %, 4 polos.

- Corriente de arranque DOL: I_start = 6,5 × 41,6 = **270 A**
- Ajuste Ib del relé 49: **41,6 A** (sin factor de servicio si SF = 1,0)
- τ supuesto por datos de placa: **25 min** (motor de 22 kW, carcasa IE 180)
- Temperatura estacionaria a 1,15 × Ib: θ_∞ = (1,15)² × 105 K ≈ **138,8 K** → temperatura punto caliente = 40 + 138,8 = 178,8 °C → **supera clase F**: el relé debe disparar
- A 1,05 × Ib: θ_∞ = (1,05)² × 105 ≈ 115,8 K → T_caliente = 155,8 °C → dentro de los 10 K de margen, el relé **no debe disparar** en régimen estacionario

Este ajuste cumple con IEC 60034-11 clase T1: no disparo a 1,05 × Ib en estacionario, disparo garantizado a 1,20 × Ib antes de alcanzar 155 °C + 10 K = 165 °C en el punto caliente.

## Conclusión

La elección entre PTC, PT100 y relé de imagen térmica no es excluyente: en motores críticos > 55 kW el diseño óptimo combina PT100 (medida continua en devanado) + ANSI 49 (protección integrada con histórico de carga) + PTC como limitador de última barrera. Para motores estándar < 22 kW, 3 PTC en serie conectados al módulo del arrancador directo cumplen IEC 60034-11 con coste mínimo. En todos los casos, el ajuste debe partir de los valores reales de placa (In, η, cos φ, τ) verificados contra la base de datos IEC del fabricante, no de valores genéricos de catálogo.
