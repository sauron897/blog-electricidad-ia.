---
title: "Instalaciones ATEX: zonas explosivas y equipos Ex según IEC 60079-14"
description: "Guía técnica para ingenieros: clasificación de zonas ATEX, EPL, tipos de protección Ex, selección de equipos según IEC 60079-14 y cumplimiento de ITC-BT-29 e ITC-BT-30."
pubDate: 2026-11-28
keywords: ["instalaciones ATEX", "IEC 60079-14", "zonas explosivas", "selección equipos Ex", "ITC-BT-29", "atmósferas explosivas"]
author: "Editor"
---

## Qué regula IEC 60079-14 y su trasposición al REBT

La serie IEC 60079 abarca desde la clasificación de zonas (IEC 60079-10-1 para gases/vapores, IEC 60079-10-2 para polvos combustibles) hasta el diseño de instalaciones eléctricas (IEC 60079-14, edición 6.0 de 2024), la inspección y mantenimiento (IEC 60079-17) y la selección y reparación (IEC 60079-19). En España, el REBT incorpora estas normas a través de la **ITC-BT-29** ("Prescripciones particulares para las instalaciones eléctricas de los locales con riesgo de incendio o explosión") y, para industrias petroquímicas e instalaciones con atmósferas de clase I, la **ITC-BT-30**. Ambas instrucciones son de cumplimiento obligatorio.

El marco legal superpone dos cuerpos normativos: la Directiva de Equipos 2014/34/UE —transpuesta al ordenamiento español por el **Real Decreto 144/2016**— para la comercialización de equipos Ex, y la Directiva de Seguridad de los Trabajadores 1999/92/CE —transpuesta por el **Real Decreto 681/2003**— que obliga al empresario a elaborar el Documento de Protección contra Explosiones (DPCE) y clasificar las zonas. La responsabilidad de la clasificación recae siempre en el titular de la instalación, no en el fabricante del equipo.

## Clasificación de zonas: gases, vapores y polvos

La frecuencia y duración de la presencia de atmósfera explosiva determina la zona. Para gases y vapores inflamables (Grupo II):

| Zona | Definición | Presencia de atmósfera explosiva |
|------|-----------|----------------------------------|
| 0 | Continua o de larga duración | > 1000 h/año |
| 1 | Probable en condiciones normales | 10–1000 h/año |
| 2 | Improbable en condiciones normales, si se da es de corta duración | < 10 h/año |

Para polvos combustibles (Grupo III):

| Zona | Definición |
|------|-----------|
| 20 | Nube de polvo combustible presente de forma continua, frecuente o durante largos periodos |
| 21 | Nube de polvo probable en condiciones normales de explotación |
| 22 | Nube de polvo improbable en condiciones normales, o si se forma, persiste sólo durante un corto periodo |

La norma de clasificación para gases es la **IEC 60079-10-1** y para polvos la **IEC 60079-10-2**. La distancia de influencia de la fuente de escape depende de los caudales de fuga, la ventilación y la LEL (límite inferior de explosividad) de la sustancia.

## Equipment Protection Level (EPL) y correspondencia con zonas

La edición actual de IEC 60079 introduce el concepto de **EPL** (Equipment Protection Level) como indicador del nivel de protección del equipo frente al riesgo de ignición:

| EPL | Descripción | Zona aplicable (gas) | Zona aplicable (polvo) |
|-----|-------------|---------------------|----------------------|
| Ga | Muy alta protección (doble fallo independiente) | 0, 1, 2 | — |
| Gb | Alta protección (dos modos de protección o un fallo) | 1, 2 | — |
| Gc | Protección mejorada (fuentes de ignición no activas en condiciones normales) | 2 | — |
| Da | Muy alta protección para polvo | — | 20, 21, 22 |
| Db | Alta protección para polvo | — | 21, 22 |
| Dc | Protección mejorada para polvo | — | 22 |

El EPL sustituyó progresivamente a la correspondencia directa por categoría de equipo (1G, 2G, 3G) del marcado ATEX. Un equipo con marcado `II 2G Ex d IIB T4 Gb` puede instalarse en zona 1 o 2, pero no en zona 0.

## Tipos de protección Ex: principios físicos y aplicación

La selección del tipo de protección Ex condiciona el diseño eléctrico y de control:

**Ex d — Envolvente antideflagrante (IEC 60079-1):** La envoltura resiste la explosión interna sin transmitirla al exterior. Exige que las juntas (gaps) sean inferiores a los valores tabulados por grupo de gas (IIA: apertura máxima 0,9 mm; IIB: 0,5 mm; IIC: 0,1 mm). Usado en motores, luminarias, cuadros de distribución en zona 1. Temperatura de servicio máx. 80 ºC en la superficie exterior.

**Ex e — Seguridad aumentada (IEC 60079-7):** No genera arcos ni chispas en condiciones normales. Exige control de temperatura de servicio: el parámetro t_E (tiempo hasta alcanzar temperatura límite con rotor bloqueado) debe ser mayor que el tiempo de disparo del relé de sobrecarga. La condición t_E ≥ T_A se verifica en obra en motores Ex e.

**Ex ia / Ex ib — Seguridad intrínseca (IEC 60079-11):** Limita la energía del circuito a valores inferiores a la MIE (mínima energía de ignición) de la atmósfera. Ex ia soporta dos fallos simultáneos (zona 0, 1, 2); Ex ib soporta un fallo (zona 1, 2). La barrera zener o galvánica que alimenta el instrumento debe instalarse en zona segura. La inductancia L y la capacitancia C del cableado son parámetros críticos: deben ser ≤ a los valores certificados del aparato.

**Ex n — Equipo no chispeante (IEC 60079-15):** Solo para zona 2. No genera arcos ni superficies calientes en condiciones normales de operación. Coste inferior a Ex d o Ex e, aplicable a aparatos en zonas de riesgo accidental.

**Ex p — Presurización (IEC 60079-2):** El interior de la envoltura se mantiene a sobrepresión positiva respecto al exterior (≥ 50 Pa medidos en el punto más desfavorable) mediante gas de purga (aire limpio o gas inerte). Requiere purga previa (≥ 5 volúmenes del recinto o de la tubería) antes de energizar. Aplicado en salas de control presurizado o cuadros que contienen equipos no-Ex.

**Ex t — Protección por envolvente para polvo (IEC 60079-31):** Impide la entrada de polvo y limita la temperatura superficial exterior por debajo de la temperatura de ignición del polvo. El grado de protección mínimo es IP6X para zonas 20 y 21, IP5X para zona 22.

## Cables en zonas ATEX: selección e instalación

IEC 60079-14 no exige un tipo de cable específico, pero sí impone requisitos de instalación que en la práctica limitan las opciones:

- **Cables armados (SWA/AWA)** con armadura de acero o aluminio: protegen contra daño mecánico y, en circuitos de seguridad intrínseca, reducen la inductancia parásita.
- **Cables mineral-insulated (MI)**: resistentes a fuego, vibración e impacto. Usados en zonas 0 y 20 en circuitos críticos.
- **Cables flexibles certificados Ex**: para conexión a equipos con vibración (motores, compresores). Deben llevar prensaestopas certificados Ex del mismo grupo que el equipo.
- **Cables de seguridad intrínseca (IS)**: identificados con franja azul continua. No deben discurrir en la misma bandeja que cables de energía para evitar transferencia capacitiva o inductiva.

Los prensaestopas y entradas de cable deben mantener el tipo de protección Ex del equipo (ej.: un equipo Ex d requiere prensaestopas certificado Ex d del mismo grupo de gas). La sección del cable afecta al parámetro de inductancia total en circuitos IS: la norma IEC 60079-25 (circuitos IS de campo) tabula la inductancia máxima admisible en función de la longitud de cable.

## Temperatura de servicio y clase de temperatura

El marcado de temperatura en equipos Ex (T1 a T6) indica la temperatura máxima de superficie:

| Clase T | Temperatura máx. superficie (ºC) |
|---------|----------------------------------|
| T1 | 450 |
| T2 | 300 |
| T3 | 200 |
| T4 | 135 |
| T5 | 100 |
| T6 | 85 |

La condición de seguridad exige: **T_max_superficie < T_ignición_gas × 0,8** (factor de seguridad). Ejemplo: acetona con T_ignición = 465 ºC → se necesita clase T1 como mínimo. Para hidrógeno (T_ignición = 500 ºC, grupo IIC) → clase T1. Para ácido sulfhídrico (T_ignición = 270 ºC, grupo IIB) → clase T3 como mínimo.

## Criterios de selección de equipos Ex en obra

La decisión de qué tipo de protección usar en cada punto de la instalación sigue esta lógica:

1. **Zona 0 / Zona 20:** Solo EPL Ga o Da. En la práctica, Ex ia (barrera IS) o Ex ma (encapsulación). Excluidos Ex d, Ex e, Ex n.
2. **Zona 1 / Zona 21:** EPL Gb o Db. Tipos Ex d, Ex e, Ex ia, Ex ib, Ex p, Ex q, Ex o. Los motores de alta potencia (> 10 kW) suelen ir en Ex e por coste y mantenimiento.
3. **Zona 2 / Zona 22:** EPL Gc o Dc. Permite Ex n (non-sparking), Ex ec (seguridad aumentada nivel c), Ex ic. La solución más económica para zona 2 es Ex nA + sello cable certificado.

**Tabla de selección rápida por tipo de equipo:**

| Equipo | Zona 1 (gas) | Zona 2 (gas) | Zona 21 (polvo) |
|--------|-------------|-------------|----------------|
| Motor BT < 10 kW | Ex e, Ex d | Ex nA, Ex e | Ex tb (IP6X) |
| Motor BT > 10 kW | Ex d, Ex p | Ex e, Ex d | Ex tb (IP6X) |
| Luminaria | Ex d, Ex e | Ex nA | Ex tb |
| Sensor 4-20 mA | Ex ia | Ex ia, Ex n | Ex ia para polvo |
| Cuadro de control | Ex p, Ex d | Ex p, Ex n | Ex p (purga) |
| Tomacorriente | Ex d (interlocked) | Ex n | Ex t |

Los motores en zona 1 en Ex e requieren verificar que el relé de sobrecarga tiene clase de disparo ≤ t_E del motor. Fabricantes como ABB, Siemens o WEG suministran el parámetro t_E en hoja de características del motor Ex e.

## Inspección inicial y continua según IEC 60079-17 e ITC-BT-29

ITC-BT-29, en su artículo 7, exige inspección inicial antes de poner en servicio y verificaciones periódicas. IEC 60079-17 define tres niveles de inspección: visual (I), estrecha (C) y detallada (D). La periodicidad máxima para instalaciones en zona 1 y zona 21 es de **3 años** para inspección estrecha y **6 años** para inspección detallada.

Los defectos que IEC 60079-17 considera como causa de desconexión inmediata (categoría D1): ausencia de prensaestopas certificados, tornillos faltantes en envolvente antideflagrante, daños visibles en la junta de Ex d, cableado IS mezclado con cableado de energía.

## Conclusión

El diseño de una instalación eléctrica en zona ATEX no es una cuestión de "cumplir el marcado ATEX": exige verificar la correspondencia EPL-zona, el tipo de protección Ex adecuado a cada equipo y función, la clase de temperatura respecto a la sustancia real, y los parámetros L/C del cableado en circuitos IS. El técnico responsable de proyecto debe conocer IEC 60079-14 (selección e instalación), IEC 60079-17 (inspección) y el contenido de ITC-BT-29, así como exigir al titular la clasificación de zonas documentada en el DPCE antes de comenzar cualquier instalación. Un error de clasificación o una sustitución de equipo Ex por otro de grupo o clase T incorrecto puede pasar desapercibida en comisionado y materializarse como accidente años después.
