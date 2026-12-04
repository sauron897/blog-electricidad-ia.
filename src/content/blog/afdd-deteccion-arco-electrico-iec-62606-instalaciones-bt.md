---
title: "AFDD: Detección de Arco Eléctrico IEC 62606 en BT"
description: "Principio de detección, tipos de arco serie y paralelo, curvas de disparo y criterios de selección de AFDDs según IEC 62606 e ITC-BT-24. Para técnicos."
pubDate: 2026-12-04
keywords: ["AFDD deteccion arco electrico IEC 62606", "arc fault detection device BT", "proteccion arco serie paralelo", "ITC-BT-24 proteccion incendio"]
author: "Editor"
---

## Fundamento físico del arco eléctrico en BT

Un arco eléctrico en baja tensión es una descarga de plasma sostenida entre conductores con una temperatura de columna de arco que puede superar los 3 000 °C. A diferencia de un cortocircuito metálico, la impedancia de arco limita la corriente a valores que frecuentemente no alcanzan el umbral de disparo magnético de un MCB estándar (curva C: 10 × In; curva D: 20 × In).

La energía disipada en el arco sigue la relación P = U_arco · I_arco, donde la tensión de arco en BT oscila entre 15 V y 70 V según la longitud y el medio. Con corrientes de arco de 2 A a 15 A en circuitos de 16 A, el MCB permanece en zona térmica durante minutos, tiempo suficiente para carbonizar el aislamiento del conductor o inflamar material combustible adyacente.

La norma IEC 60364-4-42 (Protección contra efectos térmicos, sección 422) exige medidas adicionales para locales con riesgo de incendio cuando los dispositivos de protección convencionales no garantizan la desconexión. En este contexto, IEC 62606 define los requisitos para los AFDD (Arc Fault Detection Devices).

## Tipos de fallo de arco: serie vs. paralelo

### Arco en serie (Series arc)

Se produce por discontinuidad en el conductor: conexión floja, conductor deteriorado, conector corroído. La corriente de carga pasa a través del arco, por lo que la corriente de fallo no supera la corriente de carga nominal. Un MCB de 16 A con I_carga = 8 A no detecta este fallo.

**Características físicas del arco serie:**
- Corriente: igual a la corriente de carga (1–16 A típico)
- Tensión de arco: 15–50 V
- Intermitencia: el arco se extingue y reamortigua a cada semiciclo
- Firma espectral: contenido armónico elevado en frecuencias de 10–100 kHz con modulación a frecuencia de red

### Arco en paralelo (Parallel arc)

Se origina por contacto conductor-conductor (fase-neutro o fase-PE) a través de aislamiento degradado. La corriente puede ser alta, pero en instalaciones con impedancia de bucle Z_s elevada (circuitos largos, secciones pequeñas), puede quedar por debajo del umbral magnético.

**Comparación de comportamiento:**

| Parámetro | Arco Serie | Arco Paralelo | MCB Curva C (16 A) |
|---|---|---|---|
| Corriente de fallo típica | 2–16 A | 16–1 000 A | Magnético: > 160 A |
| Tensión de arco | 15–50 V | 10–25 V | — |
| Disparo MCB garantizado | No | No siempre | Solo si I > 160 A |
| Detección por AFDD | Sí (firma HF) | Sí (dI/dt + U_arco) | — |

## Principio de detección del AFDD según IEC 62606

El AFDD integra un procesador de señal que analiza en tiempo real la forma de onda de corriente y tensión del circuito protegido. Los algoritmos de detección identifican la firma característica del arco frente a cargas no lineales que producen ruido similar (variadores, cargadores, lámparas LED con driver).

**Parámetros monitorizados:**
1. **Contenido de alta frecuencia (10–100 kHz):** los arcos generan transitorios de alta frecuencia en la corriente con amplitudes > 0,5 A_pico por semiciclo
2. **Asimetría de semiciclo (ΔI):** el arco introduce asimetría detectada por comparación de los valores pico positivo y negativo; umbral típico: ΔI/I_nominal > 15 %
3. **Duración de extinción del arco (t_ext):** en el arco serie, el arco se extingue cerca del paso por cero de tensión; el AFDD mide el ángulo de reignición
4. **Modulación de amplitud a 50 Hz:** la firma del arco intermitente aparece modulada en amplitud a frecuencia de red

La norma IEC 62606:2013+AMD2:2022 exige que el AFDD distinga entre:
- Arco de fallo (provoca disparo)
- Cargas generadoras de interferencias (no disparo): variadores VFD, dimmers, herramientas eléctricas, cargadores SMPS

**Tiempos de respuesta exigidos por IEC 62606:**

| Corriente de arco (A) | Tiempo máximo de disparo (ms) |
|---|---|
| 2,5 | 300 |
| 5 | 200 |
| 10 | 120 |
| 16 | 80 |
| 32 | 50 |
| 63 | 30 |

## Requisitos de la norma IEC 62606:2013+AMD2:2022

La versión consolidada IEC 62606:2013+AMD1:2017+AMD2:2022 (publicada en noviembre de 2022) aplica a AFDDs para:
- Circuitos monofásicos de corriente alterna
- Tensión nominal máxima: 240 V (fase-neutro)
- Corriente nominal máxima: 63 A
- Frecuencia: 50 Hz o 60 Hz

**Requisitos de inmunidad a interferencias (cláusula 9.11):**
El dispositivo no debe disparar por cargas representativas de perturbación, incluyendo:
- Motor universal (taladro, aspiradora): genera chispas en el colector → firma similar a arco
- Regulador de intensidad luminosa (dimmer): genera transitorios en el flanco de disparo del triac
- Variador de frecuencia clase C2 según IEC 61800-3: genera ruido de alta frecuencia por conmutación IGBT

## Aplicación normativa en España: ITC-BT-24 y IEC 60364-4-42

La ITC-BT-24 del REBT (versión consolidada 2019) remite a IEC 60364-4-42 para la protección contra incendios en locales con riesgo de ignición. En su apartado 422.3 se establece que, cuando no pueda asegurarse la desconexión automática en tiempo adecuado con MCB o diferencial, deben instalarse dispositivos de detección de arco.

**Locales donde ITC-BT-24 y la guía técnica del REBT recomiendan AFDD:**
- Edificios de madera o construcción combustible
- Almacenes de productos inflamables (clase BE2 según IEC 60364-5-51)
- Edificios históricos y museos
- Zonas comunes de edificios residenciales con alto riesgo de incendio
- Instalaciones en hospitales y centros de datos (junto a protección adicional)

**Situación regulatoria:** en España los AFDD no son obligatorios con carácter general; su instalación es una medida de protección adicional que puede exigirse o recomendarse en proyectos específicos con evaluación de riesgo documentada.

## Integración técnica en cuadros BT: configuraciones constructivas

Los AFDD comerciales presentan tres arquitecturas:

**Tipo 1 — AFDD + MCB integrado (1P+N):**
- ABB S-ARC1: 6–16 A, Icn 6 kA según IEC 60898-1
- ABB S-ARC1 M: 6–32 A, Icn 10 kA
- Siemens 5SM6: 6–25 A, Icn 6 kA
- Anchura en cuadro: 2 módulos de 17,5 mm → 35 mm por circuito

**Tipo 2 — AFDD modular + MCB externo:**
- Se instala en serie aguas arriba del MCB
- Permite proteger circuitos existentes sin sustituir el MCB
- Requiere coordinación de la curva I-t del MCB con el tiempo de disparo del AFDD

**Tipo 3 — AFDD + RCBO integrado (combinado):**
- Protección contra arco + sobrecarga/cortocircuito + corriente diferencial
- Anchura: 3–4 módulos de 17,5 mm

**Consideración de selectividad:** en instalaciones con jerarquía de protecciones (interruptor general + MCB de circuito), el AFDD en el circuito final no debe provocar disparos en el interruptor general. La coordinación vertical se verifica comprobando que la energía I²t del AFDD (< 10 A²s para 16 A) quede por debajo del umbral de disparo magnético del interruptor de cabecera.

## Criterios de selección y dimensionado en obra

**Paso 1 — Determinación de la necesidad:**
Evaluar si el local o instalación es de riesgo BE2 (riesgo de incendio) o BE3 (riesgo de explosión) según IEC 60364-5-51 tabla 51A. Los locales BE1 (riesgo bajo) no requieren AFDD.

**Paso 2 — Verificación de la corriente nominal:**
El AFDD debe tener In ≥ I_diseño del circuito. Para un circuito de 16 A con carga de 12 A, seleccionar AFDD-MCB de 16 A.

**Paso 3 — Compatibilidad con cargas del circuito:**
Circuitos con VFD, dimmers o herramientas de motor de colector requieren AFDD con alta inmunidad a interferencias. Verificar que el fabricante haya certificado el dispositivo con esas cargas específicas según los ensayos de la cláusula 9.11 de IEC 62606.

**Paso 4 — Coordinación con la protección diferencial:**
Si el circuito ya tiene diferencial tipo A o F, el AFDD puede instalarse aguas arriba del diferencial. Si se usa AFDD+RCBO combinado, se elimina el diferencial independiente.

**Paso 5 — Gestión de alarmas y señalización:**
Los AFDDs con módulo de comunicación (Modbus RTU, IO-Link) permiten registrar el evento de disparo, distinguiendo arco de disparo térmico o diferencial. Esta trazabilidad es especialmente útil en instalaciones industriales con SCADA.

**Tabla de selección rápida:**

| Escenario | Tipo AFDD recomendado | Norma de referencia |
|---|---|---|
| Vivienda nueva, circuito iluminación | AFDD+MCB 10A 1P+N | IEC 62606, IEC 60364-4-42 |
| Almacén madera, circuito fuerza | AFDD+RCBO 16A tipo A | IEC 62606, ITC-BT-24 |
| Circuito con variador VFD < 2,2 kW | AFDD alta inmunidad 16A | IEC 62606 cláusula 9.11 |
| Edificio histórico, circuito alumbrado | AFDD+MCB 10A con señalización | IEC 60364-4-42, ITC-BT-24 |
| Circuito con dimmer LED | AFDD con certificación dimmer | IEC 62606 ensayo dimmer |

## Conclusión

Los AFDD según IEC 62606 cierran el hueco de protección que los MCB y los diferenciales no pueden cubrir: el arco serie de baja corriente que, sin provocar disparos, mantiene una descarga de plasma a 3 000 °C durante minutos. El fundamento técnico —análisis espectral de la firma de arco en la corriente— permite distinguir el arco de fallo de las perturbaciones de cargas electrónicas, siempre que el dispositivo esté certificado para las cargas presentes en el circuito.

En España, la ITC-BT-24 y la IEC 60364-4-42 marcan el camino regulatorio: no son obligatorios con carácter general, pero sí constituyen la solución técnica adecuada para locales BE2 y BE3. La selección correcta pasa por la verificación de la compatibilidad con cargas no lineales (VFDs, dimmers), la coordinación con la protección diferencial y la planificación del espacio en cuadro (2–4 módulos por circuito según la configuración elegida).
