---
title: "Protección DC en FV: fusibles de string según IEC 62548-1 e ITC-BT-40"
description: "Criterios técnicos para fusibles de string, interruptores y seccionadores DC en instalaciones fotovoltaicas BT según IEC 62548-1:2023 e ITC-BT-40."
pubDate: 2026-11-30
keywords: ["proteccion DC fotovoltaica IEC 62548", "fusibles string IEC 60269-6", "seccionador DC fotovoltaica IEC 60947-3", "ITC-BT-40 generadores BT proteccion"]
author: "Editor"
---

## Introducción

La protección del lado de corriente continua en instalaciones fotovoltaicas plantea exigencias que no tienen equivalente en circuitos AC: la corriente de cortocircuito del array no se interrumpe por un cruce natural por cero, el arco DC persiste y puede alcanzar temperaturas superiores a 3000 °C en conectores o cajas de combiner, y el generador fotovoltaico continúa alimentando el fallo mientras haya irradiancia. La normativa específica —**IEC 62548-1:2023 + AMD1:2025**, **IEC 60364-7-712:2017** y en España el **REBT ITC-BT-40**— define los dispositivos admisibles, sus parámetros de selección y los puntos de instalación obligatorios.

Este artículo desarrolla los criterios de selección de fusibles de string, interruptores de CC, seccionadores y protecciones contra sobretensiones para el lado DC, con valores numéricos directamente aplicables en proyecto.

---

## Marco normativo aplicable

La protección DC en instalaciones FV se rige por una jerarquía normativa concreta:

| Norma | Ámbito |
|---|---|
| **IEC 62548-1:2023 + AMD1:2025** | Requisitos de diseño de arrays FV: sobreintensidad, desconexión, puesta a tierra |
| **IEC 60364-7-712:2017** | Instalaciones eléctricas de edificios — sistemas FV, protecciones BT/DC |
| **IEC 60269-6:2010 + AMD1:2021** | Fusibles tipo gPV: calibres normalizados, I²t, categorías DC |
| **IEC 60947-2 (DC)** | Interruptores automáticos en DC: capacidad de ruptura y categorías de utilización |
| **IEC 60947-3** | Seccionadores de CC: categorías DC-21A, DC-22A, DC-23A |
| **IEC 61643-32** | Dispositivos de protección contra sobretensiones (SPD) para sistemas FV DC |
| **REBT ITC-BT-40** | Instalaciones generadoras de BT en España: protecciones y conexiones a red |

La ITC-BT-40, apartado 5, exige que toda instalación generadora conectada a la red incorpore un sistema de protección que impida el funcionamiento en isla y un dispositivo de desconexión general accesible. Para la parte DC, el REBT remite a las normas IEC citadas, especialmente IEC 60364-7-712 e IEC 62548-1.

---

## Comportamiento del cortocircuito DC en arrays FV

Cuando se produce un cortocircuito en la caja de combiner o en el cable de un string, la corriente de fallo tiene dos componentes diferenciadas:

**Corriente del string en fallo:** limitada a Isc del módulo × número de módulos en serie (corriente de cortocircuito del string). Para un módulo estándar con Isc = 10 A e irradiancia de 1000 W/m², esta componente no supera 10 A.

**Corriente de retro-alimentación de strings en paralelo:** los strings sanos inyectan corriente hacia el punto de fallo. La corriente total en el fallo es:

```
I_fallo = Isc_módulo + (N_strings_paralelo - 1) × Isc_módulo
```

Para un array de 8 strings en paralelo con Isc_módulo = 10 A:
```
I_fallo = 10 + 7 × 10 = 80 A
```

Este valor —80 A a tensión DC del array— es la corriente que debe interrumpir el fusible del string en fallo. Los strings sanos sufren corriente de retro-alimentación que puede dañar módulos, cables y conectores MC4 sin la protección adecuada.

**Tensión de trabajo DC:**
Un array de 20 módulos en serie con Voc_STC = 46,1 V y temperatura mínima de -10 °C genera:
```
Voc_max = 20 × 46,1 × (1 + (-10 - 25) × 0,0030) = 20 × 46,1 × 1,105 = 1019 V_DC
```

Los dispositivos de protección deben soportar esta tensión. IEC 62548-1:2023 §6.3 exige que la tensión nominal de los dispositivos supere Voc_STC × 1,25 como criterio de selección mínimo.

---

## Fusibles de string: criterios según IEC 62548-1 y IEC 60269-6

### Cuándo es obligatorio el fusible de string

IEC 62548-1:2023, cláusula 6.5.3, establece que la protección de sobreintensidad en strings es **obligatoria** cuando:

```
N_strings_paralelo ≥ 3 → fusible obligatorio en polo + y polo −
```

Para N_p = 1 o 2, la corriente de retro-alimentación no supera la capacidad de los módulos ni del cable, y la norma permite omitir el fusible. Con N_p ≥ 3, el riesgo de daño por corriente de retro-alimentación aumenta de forma no lineal.

### Calibre del fusible (In)

IEC 62548-1:2023, cláusula 6.5.3.2, define la ventana de calibres válidos:

```
1,5 × Isc_módulo ≤ In ≤ 2,4 × Isc_módulo
```

Para un módulo con Isc_STC = 9,8 A:
```
14,7 A ≤ In ≤ 23,5 A
```

El calibre normalizado IEC 60269-6 más próximo al límite inferior es **In = 15 A**. Con In = 20 A se tiene más margen contra disparos nuisance por irradiancias transitorias, pero menor protección al cable de string. La elección depende de la corriente máxima del string y de la sección del cable:

**Verificación cable de string:** Cable H1Z2Z2-K 4 mm² Cu en bandeja perforada al aire libre (método E, IEC 60364-5-52, tabla B.52.11): Iz = 32 A. Con In = 20 A, la relación In/Iz = 0,63 < 1 → correcto. Con In = 15 A, In/Iz = 0,47 → protección más conservadora.

### Categoría gPV obligatoria (IEC 60269-6)

Los fusibles para protección de strings en CC fotovoltaica son de categoría **gPV**, definida en IEC 60269-6. No son intercambiables con gG (corriente alterna):

| Parámetro | Fusible gPV — calibre 15 A |
|---|---|
| Tensión nominal Ue | 1000 V_DC |
| Corriente nominal In | 15 A |
| Capacidad de ruptura Icu | ≥ 10 kA a 1000 V DC |
| Categoría de ensayo | Según IEC 60269-6 (ensayos DC específicos) |
| Temperatura de referencia | 40 °C |
| Dimensiones portafusibles | 10 × 38 mm o 14 × 51 mm según fabricante |

**Error frecuente en obra:** instalar fusibles gG convencionales en portafusibles de combiner box. Un fusible gG ensayado a 230 V AC no garantiza la interrupción del arco a 1000 V DC: la curva I²t y la capacidad de extinción de arco son completamente distintas. El resultado puede ser un arco sostenido que alcanza conectores y estructura metálica.

---

## Interruptores automáticos DC para PV

### Capacidad de ruptura en corriente continua

Los interruptores automáticos en CC tienen capacidad de ruptura inferior a la AC porque no existe cruce natural por cero de la corriente. La capacidad de ruptura varía con la tensión DC según la curva del fabricante. Valores orientativos para interruptores MCB estándar con certificación DC:

| Tensión DC | Capacidad de ruptura típica |
|---|---|
| 125 V DC | 10 kA (igual que AC) |
| 250 V DC | 6 kA |
| 500 V DC | 3–4 kA |
| 1000 V DC | 1–2 kA |

Verificar siempre la curva de capacidad de ruptura vs. tensión DC del fabricante. No se puede aplicar directamente la capacidad de ruptura declarada para AC.

### Número de polos en DC

Para tensiones superiores a 500 V DC, los interruptores deben conmutar al menos **2 polos en serie** (configuración 2P para hasta 500 V DC, 4P para sistemas hasta 1000 V DC). IEC 60947-2 §4.3.4 indica que la tensión nominal DC del interruptor debe ser igual o superior a la tensión máxima del sistema.

Los inversores sin transformador (transformerless) habitualmente conectan el negativo al potencial de tierra. En ese caso solo el positivo queda a tensión respecto a tierra, y algunos fabricantes permiten un interruptor unipolar de alta tensión DC. Consultar el manual del inversor y lo exigido por IEC 62548-1 §6.4 para el esquema de conexión a tierra.

---

## Seccionadores DC: categorías IEC 60947-3

El seccionador de array (entre la caja de combiner y el inversor) cumple la función de desconexión en carga. IEC 60947-3 define las categorías de utilización para DC:

| Categoría | Uso |
|---|---|
| **DC-21A** | Conexión/desconexión de cargas resistivas (no inductivas) |
| **DC-22A** | Conexión/desconexión mixta resistiva-inductiva |
| **DC-23A** | Cargas altamente inductivas (no habitual en la parte DC de arrays FV) |

Para la desconexión del array FV hacia la entrada DC del inversor se selecciona **DC-21A** o **DC-22A**. La corriente nominal del seccionador debe superar la suma de las Isc de todos los strings: para 8 strings de 10 A, Idc_max = 80 A. El seccionador debe soportar esa corriente a Voc_max del sistema (p. ej., 1000 V DC).

**Requisito ITC-BT-40:** La instalación debe disponer de un interruptor general de la parte DC, accesible y maniobrable en carga, entre el array y el inversor. Este dispositivo es el que actúa en caso de actuación del sistema anti-isla o en maniobras de mantenimiento.

---

## Criterios de selección aplicables en obra

**Checklist de protecciones DC en instalaciones FV BT (IEC 62548-1:2023 + ITC-BT-40):**

1. **Calcular Voc_max del sistema** con temperatura mínima del emplazamiento (IEC 60364-7-712 §712.312.1):
   ```
   Voc_max = N_serie × Voc_STC × (1 + (T_min − 25) × |α_Voc|)
   ```
   Si Voc_max > 1000 V → instalar equipos certificados para sistemas de tensión DC hasta 1500 V (IEC 62548-1 segunda edición en preparación).

2. **Verificar N_strings en paralelo:** N_p ≥ 3 → fusible gPV obligatorio en polo + y polo −.

3. **Dimensionar calibre fusible gPV:** 1,5 × Isc_STC ≤ In ≤ 2,4 × Isc_STC. Nunca usar fusibles gG en DC.

4. **Verificar coordinación fusible-cable:** In ≤ Iz_cable × 0,9 (aplicando factores de corrección por temperatura y agrupamiento según IEC 60364-5-52). Cable mínimo recomendado H1Z2Z2-K 4 mm² Cu para corrientes de string hasta 20 A; 6 mm² para hasta 32 A.

5. **Seleccionar interruptor DC con Icu adecuada** para Voc_max: consultar curva capacidad de ruptura vs. tensión DC. Usar ≥ 2 polos en serie para sistemas > 500 V DC; 4 polos para 1000 V DC.

6. **Instalar seccionador DC** de categoría DC-21A o DC-22A en el punto combiner box → inversor. Maniobrable en carga, accesible sin herramientas, cumpliendo ITC-BT-40 apartado 5.

7. **SPD tipo 2 DC** (IEC 61643-32): instalado en la caja de combiner, entre conductores activos y conductor de protección/tierra. Tensión máxima de trabajo UC ≥ 1,2 × Voc_max. Para arrays con N_p ≥ 2 strings, es práctica habitual aunque no siempre obligatoria por normativa — verificar exigencias del seguro y la empresa distribuidora.

8. **Verificar el esquema de conexión a tierra del array** (IEC 62548-1 §6.4): inversor sin transformador generalmente usa esquema "floating" o con capacidad de conexión de polo a tierra; leer el manual para saber si el seccionador DC debe ser bipolar o unipolar.

---

## Conclusión

La protección del lado DC en instalaciones FV requiere dispositivos certificados para corriente continua —fusibles gPV según IEC 60269-6, interruptores con capacidad de ruptura DC declarada según IEC 60947-2, seccionadores DC-21A/22A según IEC 60947-3— dimensionados con los parámetros eléctricos del array a temperatura mínima. El error más habitual en obra es aplicar fusibles gG o interruptores con capacidad de ruptura AC: ambos pueden no interrumpir el arco DC, generando riesgo de incendio sostenido. La aplicación rigurosa de IEC 62548-1:2023 e ITC-BT-40 es obligatoria en proyectos visados en España y proporciona el criterio de selección sin ambigüedad.
