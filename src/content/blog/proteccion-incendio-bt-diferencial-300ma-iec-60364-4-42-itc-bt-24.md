---
title: "Protección contra incendios en BT: diferencial 300 mA e IEC 60364-4-42"
description: "Cómo aplicar IEC 60364-4-42 e ITC-BT-24 para seleccionar diferenciales de 300 mA como protección contra incendios en instalaciones BT industriales y terciarias. Valores, coordinación y AFDD."
pubDate: 2026-12-03
keywords: ["proteccion incendio BT diferencial 300 mA IEC 60364-4-42 ITC-BT-24", "diferencial 300 mA incendio", "RCD protección incendio BT", "AFDD IEC 62606 arco electrico"]
author: "Editor"
---

La IEC 60364-4-42 establece una distinción que muchos proyectistas pasan por alto: existe una corriente de fuga demasiado baja para disparar una protección de sobreintensidad, demasiado alta para pasar desapercibida en un nudo de alta impedancia, y perfectamente capaz de incendiar un material combustible en horas. Es el rango entre 30 mA y 300 mA. Este artículo desarrolla la base física, los requisitos normativos y la lógica de selección para diferenciales de 300 mA como protección contra incendios en instalaciones de baja tensión.

## Por qué 30 mA no es suficiente para prevenir incendios

El umbral de 30 mA como corriente diferencial nominal (IΔn) está determinado por la fisiología humana: según IEC 60479-1, la corriente de fibrilación ventricular para un adulto tiene probabilidad no despreciable a partir de 30 mA durante más de 300 ms. De ahí que la IEC 61008-1 y la ITC-BT-24 impongan IΔn ≤ 30 mA en circuitos de alumbrado y tomas de uso general.

Pero la ignición de materiales sólidos o líquidos responde a otro mecanismo. Una fuga persistente de 150 mA a través de una resistencia de fallo de 1,5 kΩ disipa:

```
P = I² · R = (0,15)² · 1500 = 33,75 W
```

33,75 W mantenidos sobre papel, madera o aislamiento termoplástico alcanzan la temperatura de ignición (200–300 °C) en pocos minutos si no hay disipación suficiente. Este nivel de fuga es seis veces superior a IΔn = 30 mA pero muy inferior a cualquier magnetotérmico o fusible. Los dispositivos de sobreintensidad no detectarán el fallo.

La IEC 60364-4-42:2024 (cláusula 422.3.8) exige en instalaciones situadas en locales con materiales combustibles o de difícil extinción un dispositivo de corriente diferencial residual con IΔn ≤ 300 mA. El valor de 300 mA es el techo, no el único válido: en la práctica se utilizan 100 mA o incluso 30 mA cuando la carga lo permite.

## Características del diferencial tipo S para protección contra incendios

La protección contra incendios se instala habitualmente en el cuadro de distribución general o en el cabecera de cada cuadro secundario, aguas arriba de los diferenciales de 30 mA de los circuitos finales. Para que funcione con selectividad, debe ser de **tipo S** (selectivo), con tiempo de no actuación mínimo.

Según IEC 61008-1 e IEC 61009-1, los tiempos de no actuación y de actuación para dispositivos tipo S son:

| Corriente de prueba | Tiempo de no actuación mínimo | Tiempo de actuación máximo |
|---------------------|-------------------------------|----------------------------|
| 0,5 · IΔn           | —                             | No debe actuar             |
| IΔn                 | 60 ms (IΔn = 300 mA)          | 500 ms                     |
| 2 · IΔn             | 50 ms                         | 200 ms                     |
| 5 · IΔn             | —                             | 150 ms                     |

El tiempo de no actuación mínimo (60 ms a IΔn) es fundamental: impide que el diferencial de 300 mA type S dispare antes que el diferencial de 30 mA tipo A o AC instalado en el circuito final, que es instantáneo (tiempo de actuación máximo 300 ms a IΔn según IEC 61008-1 cláusula 9.11).

**Regla de selectividad (IEC 60947-2 Anejo H):** para garantizar selectividad vertical entre dos diferenciales en cascada, la relación entre los IΔn debe ser al menos 3:1, y el dispositivo aguas arriba debe ser de tipo S. Para IΔn = 30 mA en el circuito final, el diferencial de incendio debe tener IΔn ≥ 90 mA, lo que justifica IΔn = 100 mA o IΔn = 300 mA.

## Requisitos de ITC-BT-24 en instalaciones españolas

La ITC-BT-24 del REBT 2002, en su apartado 4, establece las medidas de protección contra contactos indirectos en sistemas TT. La obligatoriedad de los diferenciales en sistemas TT deriva de que la corriente de defecto a tierra circula por el electrodo de puesta a tierra y el terreno, impidiendo que un magnetotérmico la detecte (Zs ≫ Rph).

Para la protección contra incendios, la ITC-BT-24 remite implícitamente a la UNE-HD 60364-4-42 (transposición nacional de la IEC 60364-4-42). Los **locales o emplazamientos con riesgo de incendio** quedan definidos en IEC 60364-7-751, e incluyen:

- Locales con materiales combustibles (almacenes, carpinterías, textiles)
- Zonas con polvo combustible (industria harinera, madera, plásticos)
- Instalaciones agrícolas con heno, paja y materiales secos
- Locales con líquidos inflamables por debajo de su temperatura de inflamación

En todos estos casos, además de las medidas constructivas (canalizaciones metálicas, equipos IP adecuados), la norma exige RCD con IΔn ≤ 300 mA. El texto de la ITC-BT-24 vigente no hace mención explícita a los 300 mA en instalaciones no domésticas; sin embargo, la guía técnica del Ministerio remite a la UNE-HD 60364-4-42 y la considera de aplicación directa.

## Dispositivos de detección de arco AFDD: complemento imprescindible

El diferencial de 300 mA no detecta los arcos eléctricos en serie. Un arco en serie se origina en un conductor deteriorado o con conexión floja: la corriente total del circuito no varía significativamente (el arco no "deriva" a tierra), pero el punto de arco alcanza temperaturas superiores a 3.000 °C. Las corrientes de arco serie típicas son 1–10 A, perfectamente dentro del rango de no actuación de cualquier magnetotérmico de calibre normal.

La IEC 62606:2013 (UNE-EN 62606:2014 en España) define los **AFDD (Arc Fault Detection Devices)** como dispositivos que detectan firmas de arco en la señal de corriente: el arco introduce componentes de alta frecuencia (100 kHz–30 MHz) y perturbaciones características que el AFDD reconoce con su circuito de análisis. Criterios de detección:

- Arco paralelo: fuga de al menos 2,5 A a tierra con firma espectral de arco
- Arco serie: variación de impedancia de circuito con firma de arco, generalmente por encima de 2–3 Ω de resistencia variable a frecuencias > 10 kHz

La IEC 60364-4-42:2024 introduce en la cláusula 422.3.9 la recomendación (y en algunas categorías de locales la obligatoriedad) de instalar AFDD en los circuitos terminales de alumbrado y enchufes cuando estos discurren por zonas con materiales combustibles. Francia ya incorporó esta obligatoriedad en 2020 (NF C 15-100 §531.3.1.5) para edificios de viviendas nuevas. En España la revisión del REBT prevista para 2026 se espera que incorpore esta figura.

## Coordinación vertical: arquitectura de protección multicapa

Una instalación industrial o terciaria con riesgo de incendio debería tener la siguiente arquitectura de protección diferencial:

| Nivel | IΔn | Tipo | Función |
|-------|-----|------|---------|
| Cabecera general | 300 mA | S | Protección contra incendios + selectividad máxima |
| Cuadros secundarios | 100 mA | S | Protección contra incendios + selectividad intermedia |
| Circuitos finales | 30 mA | A o F | Protección contra contacto directo/indirecto |
| Circuitos con VFD, EV, TI | 30 mA | B | Fuga DC pulsante y continua según IEC 62423 |

La selección de tipo A, F o B en el nivel de circuito final depende de la carga:
- **Tipo AC**: solo corrientes sinusoidales puras. No válido cuando hay rectificadores.
- **Tipo A**: corrientes alternas y continuas pulsantes. Válido para la mayoría de equipos domésticos y de oficina.
- **Tipo F**: corrientes hasta 1 kHz. Para variadores de velocidad monofásicos y pequeños VFD.
- **Tipo B**: corrientes DC puras, pulsantes DC y alternas multifrecuencia. Obligatorio en cargadores EV tipo 1/2 (IEC 62955), variadores trifásicos con rectificador no controlado y algunos equipos médicos.

## Criterios de selección en obra

Cuando se acomete la selección del diferencial de 300 mA, los criterios prácticos son:

**1. Verificar la corriente de fuga total de la instalación.** La suma de corrientes de fuga de todos los receptores aguas abajo del diferencial de 300 mA debe ser inferior a IΔn/3 = 100 mA. Cables de más de 100 m en manguera tienen fugas capacitivas del orden de 1–3 mA/100 m (depende de la sección y del tipo de cable). Los VFD modernos con filtros EMC integrados pueden inyectar 10–50 mA cada uno. Si la suma supera 100 mA, considerar dividir la instalación en grupos protegidos por diferenciales independientes o aumentar IΔn.

**2. Tensión de no disparo (Uc).** El diferencial opera entre 0,85 y 1,10 de la tensión nominal. En redes con fluctuaciones frecuentes (< 195 V), comprobar el catálogo del fabricante para los modelos validados bajo estos límites.

**3. Inmunización frente a corrientes transitorias.** Los diferenciales tipo SI (superinmunizados, según IEC 61008-1 Anejo B) tienen mayor resistencia a disparos intempestivos por transitorios de maniobra (8/20 µs, tipicamente hasta 3 kA) sin reducir la sensibilidad de fuga. Recomendados en instalaciones con cargas con electrónica de potencia o en entornos con muchos transitorios de maniobra.

**4. Tipo de red.** En instalaciones TT en España (la mayoría de las domésticas y buena parte de las industriales con conexión a red pública), la protección diferencial es obligatoria. En instalaciones TN-S (propias de algunos centros industriales con trafo propio) es admisible sustituir la protección diferencial por protección de sobreintensidad correctamente coordinada con la impedancia de bucle, pero la IEC 60364-4-42 impone el diferencial de 300 mA independientemente del esquema de puesta a tierra cuando el local es de riesgo.

**5. Certificación de ensayos.** Exigir marcado CE y certificación según IEC 61008-1 (RCCB) o IEC 61009-1 (RCBO) para diferenciales puros o combinados respectivamente. Verificar que el fabricante facilita la curva de selectividad (tiempo de actuación vs. corriente) para justificar la coordinación en el proyecto.

## Conclusión

El diferencial de 300 mA tipo S es el primer eslabón de la protección contra incendios de origen eléctrico en instalaciones BT. Su fundamento físico es sólido: corrientes de fuga entre 30 mA y 300 mA son capaces de iniciar combustión en materiales ordinarios sin que ninguna protección de sobreintensidad intervenga. La IEC 60364-4-42:2024 y la UNE-HD 60364-4-42 lo exigen en locales de riesgo, y la ITC-BT-24 remite a esta normativa para instalaciones en España.

La protección completa exige además la coordinación selectiva (relación 3:1 entre IΔn en cascada, tipo S aguas arriba), la correcta selección del tipo de RCD según el perfil de carga (A, F o B), y la evaluación de los AFDD según IEC 62606 para locales con riesgo elevado. El técnico que domina esta jerarquía puede proyectar una instalación que cumpla tanto con la protección contra contactos de la ITC-BT-24 como con la protección contra incendios de la IEC 60364-4-42, sin ambigüedades ni solapes.
