---
title: "Diferencial tipo F para variadores: IEC 62423 vs tipo A y tipo B"
description: "Criterios de selección de interruptores diferenciales tipo F, A y B en instalaciones con variadores de frecuencia. Normativa IEC 62423, corrientes de fuga compuestas y tabla comparativa."
pubDate: 2026-12-11
keywords: ["diferencial tipo F variador frecuencia IEC 62423", "RCD tipo F IEC 61008-1", "corriente fuga compuesta variador", "diferencial tipo B variador trifásico", "interruptor diferencial variador frecuencia"]
author: "Editor"
---

## El problema: por qué los diferenciales convencionales no bastan con variadores

Un variador de frecuencia (VFD) introduce en el circuito de protección una morfología de corriente de fuga que el diferencial tipo AC —y en muchos casos el tipo A— no está diseñado para detectar de forma fiable. El problema no es de sensibilidad (30 mA sigue siendo 30 mA), sino de forma de onda: el diferencial tipo AC solo reconoce corrientes de fuga sinusoidales a frecuencia de red (50/60 Hz); el tipo A añade detección de corriente diferencial pulsante rectificada de media onda. Ninguno de los dos cubre el espectro real que genera un VFD.

Desde el año 2009, la norma **IEC 62423** (adoptada como **UNE-EN 62423** en España) define los requisitos adicionales para diferenciales tipo F y tipo B capaces de operar correctamente en presencia de estas corrientes compuestas. Es el complemento técnico a **IEC 61008-1** (RCCB sin protección de sobreintensidad), que sigue siendo la norma base de ensayo.

La instalación incorrecta del diferencial en circuitos con VFD genera dos fallos de protección opuestos: **disparos intempestivos** por corrientes de fuga capacitivas de alta frecuencia que superan el umbral de 30 mA, o bien **no disparo** ante corrientes de defecto con componentes de alta frecuencia o continua que el relé toroidal no procesa correctamente.

---

## Morfología de la corriente de fuga en un variador de frecuencia

La corriente de fuga en una instalación con VFD no es un fenómeno único: tiene tres componentes que coexisten y se suman vectorialmente en el conductor de protección (PE):

**1. Componente a frecuencia de red (50 Hz)**
Generada por los condensadores del filtro EMC de entrada, entre las fases y el PE. Es la componente que sí detectan tipo AC y tipo A. En variadores con filtros EMC clase C2 (IEC 61800-3), esta corriente puede superar los 10 mA en régimen permanente.

**2. Componente a frecuencia del inversor (frecuencia de conmutación)**
Los IGBTs del puente inversor conmutan habitualmente entre 2 kHz y 16 kHz. Cada conmutación genera un transitorio de dV/dt que, a través de la capacidad parásita entre los bobinados del motor y la carcasa (típicamente 1–10 nF por fase en motores estándar), inyecta corriente de alta frecuencia hacia PE. Esta corriente no es detectada por los tipos AC y A, y en dispositivos de tipo A puede reducir significativamente la corriente de disparo efectiva a 50 Hz (efecto de saturación del núcleo toroidal).

**3. Componente a frecuencia del motor**
Depende de la velocidad de consigna del variador. A baja velocidad (1–10 Hz) aparecen corrientes pulsantes que pueden incluir componentes de continua pura si se produce un defecto en el lado DC del bus intermedio.

La superposición de estas tres componentes constituye la **corriente diferencial compuesta** que define la norma IEC 62423. Un estudio de la TU Eindhoven (2021) demostró experimentalmente que diferenciales tipo A sometidos a corriente de fuga con componentes de alta frecuencia superimposed sobre los 50 Hz ven aumentada su corriente de disparo efectiva hasta 2–3 veces el valor nominal, lo que compromete la protección ante contacto directo.

---

## Tipos de diferencial y su capacidad de detección

La norma IEC 62423, en conjunción con IEC 61008-1, establece cuatro tipos de RCD según las corrientes que son capaces de detectar:

| Tipo | Corriente CA sinusoidal 50 Hz | Corriente pulsante rectif. media onda | Corriente continua alisada (≥6 mA) | Corriente compuesta hasta 1 kHz | Corriente compuesta hasta 2 kHz |
|------|-------------------------------|---------------------------------------|--------------------------------------|-----------------------------------|---------------------------------|
| **AC** | ✓ | ✗ | ✗ | ✗ | ✗ |
| **A** | ✓ | ✓ | ✗ | ✗ | ✗ |
| **F** | ✓ | ✓ | ✗ | ✓ | ✗ |
| **B** | ✓ | ✓ | ✓ | ✓ | ✓ |

El tipo F cubre el rango de **50 Hz a 1 kHz** para corrientes compuestas. El tipo B extiende la detección hasta frecuencias de varios kHz e incluye corriente continua alisada (relevante cuando el defecto ocurre en el lado DC del bus intermedio, antes del puente inversor).

---

## Diferencial tipo F: principio técnico y ámbito de aplicación

El tipo F incorpora un circuito de procesado de señal en el relé toroidal que filtra y rectifica el espectro de frecuencias entre 50 Hz y 1 kHz. En la práctica, esto se implementa mediante un rectificador de onda completa multifrecuencia en el circuito de disparo, de forma que la suma vectorial de todas las componentes de corriente dentro de ese rango actúa sobre el relé de disparo.

**Ámbito de aplicación normalizado (IEC 62423 / UNE-EN 62423):**

- Variadores de frecuencia **monofásicos** (corriente de entrada monofásica) para cargas como climatización, bombas domésticas, compresores pequeños.
- Alimentación de circuitos donde el VFD es monofásico-monofásico o trifásico-monofásico con una sola unidad en el circuito protegido.
- Circuitos donde no hay corriente continua alisada significativa en el conductor PE (ausencia de defecto en el bus DC del variador).

La norma **no** exige tipo F para variadores trifásicos con conexión directa trifásica. En ese caso, la presencia de corriente continua alisada en el PE (defectos en el puente rectificador de entrada o en el bus DC) exige **tipo B**.

---

## Diferencial tipo B: cuándo es obligatorio

El tipo B es necesario cuando existe la posibilidad de corriente diferencial continua alisada en el circuito de protección. Esto ocurre en:

**a) Variadores trifásicos con entrada trifásica directa**
Un defecto de aislamiento en el condensador del bus DC o en el puente rectificador de entrada genera corriente continua alisada hacia PE. Esta corriente satura el núcleo toroidal de los tipos AC, A y F, que dejan de disparar. Solo el tipo B tiene el circuito adicional de detección DC (bobina de Hall o circuito auxiliar de CC) que opera de forma independiente.

**b) Cargadores de vehículo eléctrico trifásicos en modo 3**
Según **IEC 62955** e **ITC-BT-52**, los puntos de recarga AC trifásicos requieren diferencial tipo B o tipo EV (que incorpora protección equivalente) para detectar posibles corrientes de falta DC del rectificador del vehículo.

**c) Inversores fotovoltaicos sin transformador**
Los inversores transformerless pueden inyectar corriente continua en la red en caso de fallo. IEC 62109-2 y el REBT (ITC-BT-40) exigen protección equivalente a tipo B aguas arriba.

**d) Sistemas de alimentación ininterrumpida (UPS) on-line doble conversión**
La arquitectura AC-DC-AC del UPS introduce corriente continua en el PE en determinadas condiciones de fallo.

---

## Criterios de selección en obra

El criterio de selección entre tipos A, F y B no es arbitrario: depende de la tipología del variador, de la tensión de alimentación y del tipo de defecto probable:

| Escenario | Tipo mínimo recomendado | Norma de referencia |
|-----------|------------------------|---------------------|
| Variador monofásico 230 V / cargas domésticas y terciario | **F** | IEC 62423, IEC 61008-1 |
| Variador trifásico 400 V / maquinaria industrial | **B** | IEC 62423, IEC 60364-4-41 |
| Cargador EV monofásico (Modo 2 / cable ICCB) | **A** o **F** | IEC 62955, ITC-BT-52 |
| Cargador EV trifásico (Modo 3 / EVSE) | **B** o **EV** | IEC 62955, ITC-BT-52 |
| Inversor FV sin transformador (conexión a red BT) | **B** | IEC 62109-2, ITC-BT-40 |
| UPS doble conversión >1 kVA | **B** | IEC 62040-1 |
| Circuito con solo cargas lineales (resistencias, incandescencia) | **AC** | IEC 61008-1 |
| Circuito con cargas electrónicas (SMPS, iluminación LED, PC) | **A** | IEC 61008-1 |

**Regla práctica adicional para tipo F:**

La corriente de fuga capacitiva permanente del filtro EMC del variador no debe superar el 30 % de la corriente diferencial nominal del relé (I∆n). Para un diferencial de 30 mA, la corriente de fuga en régimen permanente del variador no debe superar **9 mA**. Si la supera, optar por I∆n = 100 mA con temporización (tipo S), o instalar un diferencial por variador en lugar de un diferencial común aguas arriba.

**Distancia entre el diferencial y la carga:**

Los condensadores parásitos del cable de motor generan corriente de fuga proporcional a la longitud del cable y a la frecuencia de conmutación. A 4 kHz de switching y con cable de 50 m de longitud, la corriente de fuga puede superar fácilmente los 20 mA en motores de 7,5 kW. El fabricante del variador debe indicar la corriente de fuga típica con la longitud de cable de motor instalada.

---

## Comparativa de respuesta al defecto

Para un defecto de aislamiento que genera 30 mA de corriente de falta a 300 Hz compuesta con 50 Hz:

| Tipo diferencial | Respuesta | Consecuencia |
|-----------------|-----------|--------------|
| AC | No detecta 300 Hz | No disparo → riesgo eléctrico |
| A | Detecta parcialmente; Iop efectiva puede ser 60–90 mA | Disparo tardío o no disparo |
| F | Detecta combinación 50 Hz + 300 Hz como suma vectorial | Disparo correcto en ≤300 ms (I∆n 30 mA) |
| B | Detecta igual que F + componente DC | Disparo correcto |

El tiempo de disparo máximo a I∆n para tipo F según IEC 62423 es de **300 ms** a la corriente de falta nominal y de **40 ms** a cinco veces I∆n (5 × 30 mA = 150 mA), idéntico al de los tipos A y B estándar sin temporización.

---

## Conclusión

La selección del tipo de diferencial en circuitos con variadores de frecuencia no es una cuestión de preferencia del instalador: está reglada por IEC 62423 y, en España, por UNE-EN 62423. El tipo F es la solución mínima para variadores monofásicos donde la corriente de defecto se limita al espectro compuesto hasta 1 kHz sin componente continua alisada. Para variadores trifásicos alimentados directamente, el tipo B es obligatorio porque la corriente continua en el bus DC puede aparecer en el PE en condición de defecto, bloqueando los tipos A y F.

En la práctica de obra, la validación del tipo correcto requiere consultar la documentación del variador (el fabricante siempre especifica el tipo de diferencial compatible) y calcular la corriente de fuga capacitiva del filtro EMC en función de la longitud del cable de motor instalado. Instalar un diferencial tipo A o AC aguas arriba de un variador trifásico industrial no cumple la normativa y deja la instalación sin protección diferencial efectiva ante determinados defectos de aislamiento.
