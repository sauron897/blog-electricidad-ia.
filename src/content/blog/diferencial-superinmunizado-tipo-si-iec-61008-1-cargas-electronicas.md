---
title: "Diferencial tipo SI superinmunizado: rechazo HF e IEC 61008-1"
description: "Interruptores diferenciales tipo SI: curva de respuesta en frecuencia, ensayo a 1 kHz, comparativa con tipo A/B/F y criterios de selección para cargas electrónicas según IEC 61008-1."
pubDate: 2026-12-02
keywords: ["diferencial superinmunizado tipo SI", "IEC 61008-1 diferencial alta frecuencia", "corriente fuga alta frecuencia variador", "RCCB tipo SI cargas electronicas", "disparo intempestivo diferencial electrónica potencia"]
author: "Editor"
---

## Corrientes de fuga de alta frecuencia y el problema del disparo intempestivo

Las instalaciones eléctricas modernas contienen una fracción creciente de cargas basadas en electrónica de potencia: variadores de frecuencia (VFD), fuentes de alimentación conmutadas (SMPS), cargadores de vehículo eléctrico modo 3 y 4, inversores fotovoltaicos, y equipos de climatización inverter. Todos estos dispositivos comparten un rasgo estructural: conmutan tensión a frecuencias que van de 2 kHz a más de 20 kHz, y el condensador de filtro de modo común que llevan entre el bus DC y tierra —generalmente situado entre fase y PE— genera una corriente de fuga permanente de alta frecuencia hacia el conductor de protección.

Esa corriente no representa riesgo de electrocución: su frecuencia la hace prácticamente inocua para el tejido humano (la impedancia corporal cae con la frecuencia, pero la fibrilación ventricular sólo se induce de forma eficiente en el entorno de los 50/60 Hz). Sin embargo, un diferencial estándar de tipo AC o tipo A no discrimina la frecuencia del residual: detecta la componente vectorial total y puede disparar antes de alcanzar el umbral de 30 mA a 50 Hz cuando existe una corriente continua de alta frecuencia superpuesta.

El resultado operacional es el disparo intempestivo —nuisance tripping en la literatura IEC—, que provoca paradas de proceso en instalaciones industriales, pérdida de producción y en ocasiones el mal entendido de que "el diferencial está defectuoso". La solución normativa es el diferencial tipo SI (Super Immunized), recogido en las ediciones actuales de **IEC 61008-1** (Residual current operated circuit-breakers without integral overcurrent protection for household and similar uses — RCCB — Part 1: General rules) y su equivalente UNE-EN 61008-1.

---

## Fundamento físico: modelo de la corriente de fuga en electrónica de potencia

El circuito equivalente de un variador de frecuencia trifásico conectado a red 400 V muestra una capacidad parásita C_pe entre bus DC y PE del orden de **100 nF a varios µF**, dependiendo del filtro EMC instalado (Clase C2 o C3 según IEC 61800-3). Con una tensión de modo común de amplitud V_cm y frecuencia de conmutación f_sw, la corriente de fuga resulta:

```
I_fuga = V_cm × 2π × f_sw × C_pe
```

Para un variador típico con V_cm = 300 V, f_sw = 8 kHz y C_pe = 500 nF:

```
I_fuga ≈ 300 × 2π × 8000 × 500×10⁻⁹ ≈ 7,5 mA (pico)
```

Este valor es estrictamente de alta frecuencia (8 kHz), y a 50 Hz la corriente de fuga del mismo variador podría ser inferior a 1 mA. Un diferencial de tipo A, que según **IEC 61008-1 cláusula 8.1** debe responder a corrientes residuales alternas senoidales y pulsantes unidireccionales, detecta la componente de alta frecuencia y puede disparar cuando el residual total acumulado supera IΔn.

---

## Clasificación de tipos de diferencial según IEC 61008-1 y comportamiento en frecuencia

| Tipo | Componentes detectadas | Banda de respuesta efectiva | Aplicación típica |
|------|------------------------|-----------------------------|--------------------|
| AC   | Solo AC senoidal 50 Hz | 50 Hz | Cargas resistivas e inductivas puras |
| A    | AC senoidal + DC pulsante | 50 Hz – ~1 kHz | Cargas monofásicas con rectificador (lavadoras, calefactores) |
| F    | AC + DC pulsante + HF hasta ~1 kHz | 50 Hz – 1 kHz | Variadores monofásicos, cargadores EV monofásicos |
| **SI** | AC senoidal con inmunización reforzada ante HF | 50 Hz (inerte a HF no peligrosa) | Instalaciones con múltiples cargas electrónicas |
| B    | AC + DC pulsante + DC puro + HF hasta 1 kHz–20 kHz | DC – 20 kHz | Variadores trifásicos, fotovoltaica con inversor transformerless |
| B+   | Igual que B con extensión hasta 20 kHz | DC – 20 kHz | Alta densidad de carga electrónica trifásica |

El tipo SI no amplía la banda de detección hacia frecuencias más altas: al contrario, incorpora un filtro de respuesta en frecuencia que **atenúa la sensibilidad del relé de corriente residual para corrientes de alta frecuencia** que no representan riesgo de electrocución, mientras mantiene la sensibilidad plena a 50 Hz.

---

## Ensayo normativo del tipo SI: IEC 61008-1 cláusula 9 (Annex B)

La norma IEC 61008-1 en su edición 3.2 define para los dispositivos SI una secuencia de ensayo de inmunización específica:

**Ensayo de armónicos a 1 kHz:**
- Corriente de ensayo: **8 × IΔn** a 1 kHz (es decir, 240 mA para un diferencial de 30 mA)
- El dispositivo no debe disparar durante la aplicación de esta corriente de alta frecuencia
- A continuación se aplica la corriente de disparo nominal a 50 Hz: el dispositivo debe disparar en ≤ 300 ms (clase general) o ≤ 40 ms (clase S)

**Ensayo de transitorio por rayo:**
- Corriente impulsiva de forma 8/20 µs con amplitud 200 A cresta
- El dispositivo no debe disparar ni resultar dañado

**Ensayo de conducción de alta frecuencia:**
- Tensión de 10 V eff aplicada en modo diferencial sobre la bobina de disparo entre 150 kHz y 30 MHz
- Verificación de no-disparo

Estos ensayos confirman que el SI tolera las perturbaciones típicas generadas por electrónica de potencia sin activar el mecanismo de disparo, siempre que la corriente a 50 Hz se mantenga por debajo de IΔn.

---

## Criterios de selección: SI vs A vs B vs F

La selección del tipo de diferencial para una instalación con cargas electrónicas depende de tres factores: la topología del rectificador de la carga, la presencia de componente DC en la corriente residual, y el número de circuitos protegidos por un único dispositivo.

**Regla 1 — Topología de rectificador:**
- Carga con rectificador monofásico de onda completa (single-phase bridge): puede generar DC pulsante → mínimo tipo A o F
- Carga con rectificador trifásico en puente de diodos o IGBT sin transformador de aislamiento: puede generar DC continua → **obligatorio tipo B** según IEC 60364-7-722 (EV) e IEC 61800-5-1 (variadores)
- Carga puramente resistiva con filtro EMC activo: sin componente DC → tipo A o SI

**Regla 2 — Corriente de fuga total en el circuito:**
La IEC 60364-4-41 (implementada en ITC-BT-24 del REBT) exige que la corriente de fuga permanente del circuito sea inferior a IΔn / 3 para evitar disparos en servicio. Para un diferencial de 30 mA, la corriente de fuga máxima admisible de los equipos conectados es 10 mA.

Un solo variador de media potencia puede generar fácilmente 3–7 mA. Con 3 variadores bajo el mismo diferencial la suma puede acercarse o superar 30 mA, y la probabilidad de disparo por corriente de fuga capacitiva se hace significativa.

La solución normativa admite dos caminos:
1. **Un diferencial tipo B por variador** (recomendación de IEC 61800-5-1 §4.3.5.4): protección individual, corriente de fuga total referida al IΔn de cada aparato
2. **Diferencial tipo SI aguas arriba** con diferenciales individuales tipo A o F en cada circuito: el SI no dispara por las fugas HF acumuladas, y los individuales de aguas abajo protegen persona a persona

**Regla 3 — Clase de desconexión (tiempo):**
En instalaciones con procesos continuos (planta química, línea de producción) se recomienda tipo SI clase S (selectivo): tiempo de disparo entre 130 ms y 500 ms a IΔn, y no-disparo garantizado a 0,5 × IΔn durante 200 ms. Esto permite que el diferencial aguas abajo actúe primero en caso de fallo real.

**Tabla resumen de selección:**

| Escenario | Tipo recomendado | Base normativa |
|-----------|-----------------|----------------|
| Iluminación LED con driver SMPS | A o SI | IEC 61008-1 |
| Variador trifásico con filtro EMC | B o B+ | IEC 61800-5-1, IEC 60364-7-722 |
| Variador monofásico (p.ej. inverter climatización) | F o A-SI | IEC 61008-1 Annex B |
| Cargador EV tipo 2 (modo 3, monofásico) | A o F | ITC-BT-52, IEC 62955 |
| Cargador EV tipo 2 (modo 3, trifásico) | B | ITC-BT-52, IEC 62423 |
| Inversor fotovoltaico con transformador | A | IEC 60364-7-712 |
| Inversor fotovoltaico transformerless | B | IEC 60364-7-712 §712.413.1.1.1 |
| Múltiples cargas electrónicas bajo un diferencial general | SI clase S | IEC 61008-1 Annex B |
| SAI doble conversión con entrada trifásica | B | IEC 62040-3 |

---

## Integración en el esquema de protección: coordinación de selectividad

Un esquema habitual en cuadros industriales con alta densidad de electrónica de potencia combina:

1. **Diferencial general SI clase S, 300 mA** en la cabecera del cuadro secundario
2. **Diferencial tipo B 30 mA** individual en cada circuito de variador trifásico
3. **Diferencial tipo A o F 30 mA** en circuitos de cargas monofásicas con electrónica

La selectividad temporal garantiza que un fallo de aislamiento real en un circuito individual (If > 30 mA a 50 Hz) dispare el diferencial aguas abajo en < 40 ms sin actuar el general SI, que sólo intervendrá si el inferior falla o si la corriente de fuga supera 300 mA.

El cálculo de selectividad debe verificar que IΔn_general ≥ 3 × IΔn_downstream para garantizar no-disparo del superior ante disparo del inferior, según los criterios de la guía IEC TR 61008-2-1.

**Verificación de la impedancia de bucle:** para asegurar el tiempo de desconexión automática ≤ 0,4 s según IEC 60364-4-41, la impedancia de bucle Zs debe satisfacer:

```
Zs ≤ U₀ / (k × I₅ × IΔn)
```

donde U₀ = 230 V y k = 1 para diferenciales no temporizados. Con IΔn = 30 mA, Zs ≤ 7667 Ω — es decir, el criterio diferencial no impone límite práctico a Zs, a diferencia del criterio magnetotérmico.

---

## Conclusión

El diferencial tipo SI resuelve el problema operacional de los disparos intempestivos en instalaciones con múltiples cargas electrónicas sin renunciar a la protección contra contacto indirecto a 50 Hz. Su ensayo normativo a 8 × IΔn a 1 kHz (IEC 61008-1 Annex B) es el criterio de cualificación que el instalador debe exigir al fabricante. 

No reemplaza al tipo B en circuitos con variadores trifásicos sin transformador de aislamiento: la componente DC continua en la corriente residual requiere detección galvánica, que sólo ofrecen los tipos B y B+. Tampoco reemplaza la protección individual de cada circuito. El SI pertenece al nivel de cabecera de cuadro o subcuadro como elemento de coordinación; los diferenciales especializados (B, F) protegen cada carga individualmente.

La combinación correcta —SI en cabecera, B/F individuales por circuito— cumple tanto IEC 60364-4-41 como IEC 61800-5-1, elimina los disparos por fuga capacitiva y mantiene la selectividad temporal necesaria para instalaciones industriales continuas.
