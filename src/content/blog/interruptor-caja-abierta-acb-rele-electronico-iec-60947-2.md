---
title: "ACB en BT: ajuste de relé electrónico LSI según IEC 60947-2"
description: "Guía técnica para el ajuste de relés electrónicos LSI en interruptores de caja abierta (ACB). Funciones L, S, I, G, selectividad y coordinación IEC 60947-2."
pubDate: 2026-12-06
keywords: ["interruptor caja abierta ACB", "relé electrónico LSI IEC 60947-2", "ajuste ACB BT selectividad", "coordinacion protecciones cuadro BT"]
author: "Editor"
---

## Qué es un ACB y cuándo se aplica en instalaciones BT

El interruptor de caja abierta (ACB, *Air Circuit Breaker*) es el dispositivo de protección de cabecera en cuadros de distribución de baja tensión de media y gran potencia. A diferencia de los MCCB, el ACB trabaja en aire y dispone de cámaras de extinción de arco con rejillas de desionización que lo habilitan para corrientes nominales desde 630 A hasta 6300 A con poderes de corte de hasta 150 kA en 415 V según IEC 60947-2.

La norma IEC 60947-2:2016+AMD1:2020 define dos categorías de utilización relevantes para ACB:
- **Categoría A**: sin retardo intencional en la función de cortocircuito (instantáneo puro).
- **Categoría B**: con retardo intencional (*short time delay*, STD) en la protección de cortocircuito, esencial para lograr selectividad cronométrica con dispositivos aguas abajo.

Los ACB categoría B equipan siempre relé electrónico con funciones LSI o LSIG, siendo este tipo el estándar en interruptores generales de transformador (IGT), interruptores de acometida a cuadros secundarios y en barras de distribución industriales con potencias instaladas superiores a 400 kW.

## Funciones del relé electrónico LSI/LSIG

El relé electrónico integrado en el ACB gestiona cuatro funciones independientes, cada una con umbral y retardo ajustables:

### Función L — Protección de sobrecarga (Long time)

Protege al cable y la carga contra sobrecargas térmicas. La corriente de ajuste **Ir** se regula entre 0,4 × In y 1,0 × In en pasos normalizados. El tiempo de retardo térmico **tR** es una curva inversa dependiente del cuadrado de la corriente (tipo I²t), con constantes de tiempo típicas de 3 s, 6 s, 9 s, 12 s o 18 s a 6 × Ir.

Criterio de ajuste: `Ir ≥ Ib` (corriente de empleo del circuito) y `Ir ≤ Iz / 1,45` (intensidad admisible del cable según IEC 60364-4-43).

### Función S — Cortocircuito de corto retardo (Short time)

Permite retardar el disparo ante cortocircuitos moderados para lograr selectividad con los MCCB aguas abajo. Los parámetros son:

- **Isd**: umbral de disparo, ajustable entre 1,5 × Ir y 10 × Ir.
- **tsd**: retardo intencional (0,1 s / 0,2 s / 0,3 s / 0,4 s). En el ACB de cabecera se usa el mayor retardo compatible con la energía térmica que soportan los cables.

La energía específica acumulada durante el retardo debe satisfacer la condición adiabática según IEC 60364-4-43: `I²t ≤ k²S²`, donde *k* = 115 para cobre con aislamiento PVC y *S* es la sección del conductor.

### Función I — Instantáneo (Instantaneous)

Disparo sin retardo para corrientes de cortocircuito máximas que superan la capacidad del retardo de la función S. Umbral **Ii** ajustable entre 2 × In y 15 × In, o desactivable (∞) cuando se confía toda la protección de cortocircuito a la función S.

La desactivación del instantáneo solo es admisible si `Icw ≥ Icc_max`, siendo **Icw** la corriente de corta duración admisible del ACB, típicamente igual a In durante 1 s, o según el valor del fabricante para el tiempo de retardo elegido.

### Función G — Protección de tierra (Ground fault)

Disponible en variantes LSIG. Detecta corriente de fallo a tierra **Ig** mediante un transformador toroidal sobre los cuatro polos. Ajuste: Ig entre 0,2 × In y 0,9 × In, con retardo tg entre 0,1 s y 0,4 s. Aplicable en esquemas TN-S e IT donde la corriente de falta circula por el conductor neutro o de protección y no se detecta correctamente solo por la función L.

## Parámetros normalizados y tabla de ajuste

La siguiente tabla resume los rangos de ajuste normalizados para un ACB de 1600 A con relé tipo LSI:

| Función | Parámetro | Rango ajuste | Paso típico |
|---------|-----------|-------------|-------------|
| L — Sobrecarga | Ir | 0,4 – 1,0 × In | 0,05 × In |
| L — Tiempo | tR a 6×Ir | 3 – 18 s | 3 s |
| S — Umbral | Isd | 1,5 – 10 × Ir | 0,5 × Ir |
| S — Retardo | tsd | 0,1 – 0,4 s | 0,1 s |
| I — Umbral | Ii | 2 – 15 × In | desactivable |
| G — Umbral | Ig | 0,2 – 0,9 × In | 0,1 × In |
| G — Retardo | tg | 0,1 – 0,4 s | 0,1 s |

Valores coherentes con IEC 60947-2 Anexo A y base de datos GElectrical (interruptores categoría B, curva inversa tipo S, 230/400 V AC).

## Coordinación y selectividad según IEC 60947-2

La norma IEC 60947-2 define la **selectividad total** cuando el dispositivo aguas abajo abre ante cualquier corriente de falta sin que el aguas arriba inicie la apertura. La **selectividad parcial** se da hasta un límite de selectividad Is (corriente por encima de la cual ambos abrirían simultáneamente).

### Selectividad cronométrica (tiempo-corriente)

Es el método primario con ACB de categoría B: el ACB de cabecera retarda su función S mientras el MCCB aguas abajo abre con su función instantánea. Condición necesaria:

```
t_S(aguas_arriba) > t_I(aguas_abajo) + margen_operativo
```

El margen operativo estándar es **0,1 s** para compensar tolerancias de disparo. Con un MCCB de 400 A cuyo tiempo máximo de apertura instantánea es 20 ms, el ACB de 1600 A debe ajustarse con tsd ≥ 0,1 s (preferiblemente 0,2 s con margen real de 180 ms).

### Selectividad amperimétrica

Complementaria a la cronométrica. Se asegura que el umbral instantáneo del ACB (Ii) supere siempre la corriente de cortocircuito máxima previsible aguas abajo de los MCCB. Si el ACB tiene Ii = ∞ (función I desactivada), la selectividad amperimétrica es total en ese nivel mientras Icw del ACB sea superior a Icc_max.

### Límite de selectividad Is

Según IEC 60947-2 Tabla F.1, para dos interruptores en serie sin retardo, la selectividad solo está garantizada hasta `Is = min(Icu_downstream, Isd_upstream / 1,2)`. El factor 1,2 corresponde a la tolerancia de intervención máxima del instantáneo indicado por la norma. Para ACB con función S activa, Is puede extenderse hasta el valor Icw del interruptor aguas arriba.

### Ejemplo de coordinación ACB 2000 A + MCCB 630 A

Datos:
- Icc en barras: 50 kA (simétrico)
- Icc aguas abajo de MCCB 630 A: 30 kA

Ajuste ACB 2000 A (relé LSIG):
- Ir = 2000 A (1,0 × In)
- Isd = 6000 A (3 × Ir)
- tsd = 0,3 s
- Ii = ∞ (desactivado; Icw del ACB = 65 kA durante 1 s)

Ajuste MCCB 630 A (categoría A):
- Ir = 630 A
- Ii = 5000 A (instantáneo fijo)

Selectividad: para Icc < 5000 A abre MCCB solo. Para Icc entre 5000 A y 50 kA, el MCCB abre en < 20 ms y el ACB, con tsd = 0,3 s, no llega a abrir. Selectividad total hasta 50 kA ✓

## Criterios de selección de ACB para obra

La elección del ACB en campo requiere verificar seis parámetros:

1. **In nominal**: debe satisfacer `In ≥ Ib` e `In ≤ Iz_cable`.
2. **Icu**: poder de corte último debe superar la corriente de cortocircuito máxima en el punto de instalación (calculada según IEC 60909). Valores normalizados IEC 60947-2: 25, 50, 65, 100, 150 kA.
3. **Icw**: corriente de corta duración admisible. Determina si la función S puede activarse sin dañar el interruptor. Verificar para el retardo tsd elegido: `I²cc × tsd ≤ Icw² × 1 s`.
4. **Categoría B**: obligatoria si se requiere selectividad cronométrica con dispositivos aguas abajo.
5. **Versión 3P / 4P**: 4 polos en esquemas TN-S con neutro distribuido o en acometidas con posible desequilibrio de fases. Atención: en esquemas TN-C el neutro no debe interrumpirse (IEC 60364-5-54).
6. **Relé LSIG vs LSI**: seleccionar LSIG cuando exista riesgo de falta a tierra difícil de detectar con la función L (motores, cables largos con alta capacitancia parásita).

### Verificación de energía térmica durante el retardo S

Para cada configuración de tsd, comprobar que el cable de acometida no supera la limitación adiabática:

```
Icc_max² × tsd ≤ (k × S)²
```

Ejemplo: cable 185 mm² Cu PVC (k = 115), Icc = 30 kA, tsd = 0,2 s:
`(30.000)² × 0,2 = 1,8 × 10⁸` vs. `(115 × 185)² = 4,52 × 10⁸` → Margen: 2,5 ✓

Con sección 95 mm² Cu PVC el margen cae a 1,2, límite aceptable pero sin holgura.

## Conclusión

El ACB con relé electrónico categoría B es la solución de protección cuando se requiere selectividad cronométrica en cuadros de distribución BT con corrientes superiores a 630 A. El ajuste correcto de las funciones L, S e I según IEC 60947-2 —verificando la condición adiabática del cable durante tsd y el Icw del interruptor— garantiza tanto la protección de la instalación como la continuidad de suministro ante faltas parciales aguas abajo. La combinación ACB con función S activa + MCCB de categoría A es el esquema de coordinación más eficiente en la mayoría de cuadros industriales de distribución en BT.
