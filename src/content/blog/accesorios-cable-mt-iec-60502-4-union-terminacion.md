---
title: "Accesorios de cables MT 20 kV: uniones y terminaciones IEC 60502-4"
description: "Selección, montaje y verificación de accesorios para cables MT XLPE según IEC 60502-4: tipos, niveles dieléctricos, descargas parciales y criterios de obra."
pubDate: 2026-12-09
keywords: ["accesorios cable MT IEC 60502-4", "union terminacion cable 20kV", "empalme cable XLPE media tension", "terminacion enchufable cable MT"]
author: "Editor"
---

## Alcance de IEC 60502-4 y clasificación de accesorios

La norma **IEC 60502-4** (edición 2010 + AMD1:2014) establece los métodos de ensayo y requisitos de rendimiento para accesorios —uniones, terminaciones y conectores— de cables de distribución de tensión nominal **1,8/3 kV a 18/30 kV** con aislamiento extruido (XLPE o EPR). En España, su transposición es la **UNE-EN 60502-4**.

Los accesorios se clasifican por:

| Parámetro | Criterio |
|---|---|
| Tensión nominal *U₀/U* | 3,6/6 · 6/10 · 8,7/15 · 12/20 · 18/30 kV |
| Tipo funcional | Terminación interior, terminación exterior, unión (rígida o deslizable) |
| Tecnología constructiva | Termorretráctil (TS), Fríorretráctil (CS), Preamoldeado (PM), Enchufable (separable) |
| Categoría de tensión de test | Categoría A (ensayo en seco) · Categoría B (ensayo bajo agua) |

Para redes de distribución peninsular a **20 kV** (U₀/U = 12/20 kV, Um = 24 kV) se aplica la categoría de tensión más rigurosa de los ensayos tipo descritos en el Anexo A de IEC 60502-4.

## Niveles dieléctricos de ensayo para 20 kV (12/20 kV)

Los ensayos tipo definidos en IEC 60502-4 para U₀/U = 12/20 kV incluyen:

| Ensayo | Nivel de ensayo | Duración |
|---|---|---|
| Tensión a frecuencia industrial (AC) | **42 kV** (fase-tierra) | 5 min (seco) / 1 h (sumergido) |
| Impulso de rayo (LI) | **125 kVp** (1,2/50 µs) | 10 impulsos positivos + 10 negativos |
| Descargas parciales (DP) | Nivel de test: **24 kV**; límite: **≤ 10 pC** | según IEC 60270 |
| Tensión de maniobra (SI) | 95 kVp | solo para Um > 52 kV, no aplica a 20 kV |

El límite de **10 pC** a 24 kV es el punto de referencia de mayor exigencia práctica. Un accesorio que supera este nivel en recepción indica defectos de montaje: contaminación en la interfaz, huecos de aire, herramientas inadecuadas o preparación incorrecta del cable.

La tensión de ensayo de 42 kV (3,5·U₀) garantiza un factor de envejecimiento suficiente para redes que operan con sobrecargas transitorias de tensión debidas a ferroresonancias o maniobras en redes con neutro aislado (esquema IT en MT española, habitual en distribución rural).

## Preparación del cable: longitudes de pelado y acabado de pantalla semiconductora

El montaje correcto comienza con la preparación geométrica del cable. Para un cable tipo **HEPRZ1 12/20 kV** con sección 240 mm² Al (designación UNE habitual en distribución), las longitudes de pelado típicas según el constructor del accesorio son:

| Zona | Capa eliminada | Longitud orientativa |
|---|---|---|
| Zona de control de campo | Pantalla semiconductora exterior | 70–120 mm desde el corte de la cubierta |
| Zona de aislamiento expuesto | Ninguna (superficie pulida) | depende del diseño del accesorio |
| Zona del conductor | Aislamiento + semiconductora interior | según longitud de empalme |

La **pantalla semiconductora** es el punto crítico: debe cortarse con herramienta de corte en frío (nunca cuchillo calentado) y la transición semiconductora-aislamiento debe ser escalonada o biselada a ≤ 30°. Rebabas o escalones mayores generan concentración de campo eléctrico y disparan las descargas parciales durante los ensayos de puesta en servicio.

La limpieza del aislamiento XLPE debe realizarse con disolvente no dejante (heptano o IPA al 99,5 %) en sentido radial, nunca longitudinal. El uso de papel de lija es compatible solo si es de grano fino (≥ 240) y se termina con disolvente; granos gruesos implantan contaminantes en el XLPE.

## Comparativa de tecnologías: termorretráctil, friorretráctil y preamoldeado

| Criterio | Termorretráctil (TS) | Friorretráctil (CS) | Preamoldeado (PM) | Enchufable separable |
|---|---|---|---|---|
| Principio de control de campo | Tubo termorretráctil de control de campo (SCC) | Elemento de silicona precomprimido | Elemento vulcanizado en fábrica | Cono deflector integrado en la pieza |
| Equipo necesario en obra | Soplete propano/butano | Ninguno | Prensa hidráulica (crimping) + útiles específicos | Llave de par calibrada |
| Sensibilidad a la temperatura | Riesgo de sobrecalentamiento XLPE (>120 °C) si se aplica calor excesivo | Ninguna; trabajo en frío seguro | Ninguna | Ninguna |
| Interfaz dieléctrica | Adhesivo hot-melt + deformación radial | Presión radial permanente del elastómero | Vulcanizado en fábrica, interfaz homogénea | Lubricante de silicona normalizado |
| Idoneidad para espacio reducido | Alta (componentes flexibles) | Alta | Media (molde rígido) | Media-baja (dimensiones fijas) |
| Riesgo principal | Preparación de longitudes y temperatura | Contaminación antes de retirar el núcleo | Almacenamiento (humedad en la interfaz) | Par de apriete incorrecto del cono |
| Precio relativo (orientativo) | 1× | 1,5–2× | 2–3× | 3–5× |

Los accesorios **preamoldeados y enchufables** dominan las redes de distribución de nueva implantación (celdas compactas RMU) por sus menores tiempos de montaje y la eliminación del factor humano en la interfaz. Los **friorretráctiles** son la opción más habitual para reparaciones en campo o ampliaciones de redes existentes donde el espacio es limitado.

## Criterios de selección aplicables en obra

**Por condición de instalación:**
- Cable en bandeja o galería ventilada con espacio suficiente → preamoldeado o enchufable separable tipo T o codo (UNE-EN 50180/50181 para 24 kV).
- Cable en canalización enterrada directa o en tubo, con espacio muy restringido → friorretráctil o termorretráctil.
- Reparación de urgencia en campo (lluvia, baja temperatura) → friorretráctil (CS) por ausencia de llama y trabajo en frío.

**Por tipo de red (neutro):**
- Red con neutro rígidamente puesto a tierra (TN-S en BT, neutro sólido MT poco habitual en España) → tensiones de falta limitadas; accesorios de categoría estándar.
- Red con neutro aislado o compensado Petersen (IT en MT española según REBT y normativa REE) → sobretensiones de falta fase-tierra pueden alcanzar **√3 · U₀ de forma sostenida**; exige accesorios con nivel de aislamiento adecuado a Um = 24 kV y ensayo bajo agua (Categoría B de IEC 60502-4).

**Por geometría del cable:**
- Cable unipolar: terminaciones y uniones de geometría circular, compatibles con diámetro exterior del aislamiento. Verificar siempre el rango de diámetros admisibles del accesorio (Di mín/máx del catálogo).
- Cable tripolar en mazos o sectorial: requiere accesorios específicos para geometría tripolar; los unipolares no son intercambiables.

**Verificación tras montaje según IEC 60502-4:**
La norma prescribe, como ensayo de rutina post-instalación:
1. Tensión AC a **2,5 · U₀ = 30 kV** durante **5 minutos** (o tensión de muy baja frecuencia, VLF, a 0,1 Hz equivalente).
2. Medida de descargas parciales a **1,73 · U₀ = 20,7 kV** con límite de **≤ 10 pC** (coherente con IEC 60270 y según criterio de red distribuidora).

La prueba VLF (Very Low Frequency) a 0,1 Hz se acepta en instalaciones existentes como alternativa al AC industrial, ya que el equipo es portátil. Para redes de nueva construcción, la prueba a 50 Hz sigue siendo la referencia normativa.

## Conclusión

La fiabilidad de un cable MT de 20 kV depende en igual medida de la calidad del cable y de la de sus accesorios. IEC 60502-4 establece los ensayos tipo y de rutina que garantizan el rendimiento dieléctrico a largo plazo. En obra, los puntos de fallo más frecuentes son la preparación deficiente de la pantalla semiconductora, la contaminación de la interfaz y el uso de accesorios con rango de diámetro incorrecto. Para redes con neutro aislado, el nivel de aislamiento a Um = 24 kV y los ensayos bajo agua de categoría B son obligatorios, no opcionales.

Verificar siempre el cruce entre el diámetro sobre aislamiento del cable real (medido con pie de rey) y el rango admisible del accesorio antes de abrir el embalaje: una incompatibilidad dimensional detectada en taller cuesta cero; detectada en zanja, cuesta días de trabajo y el coste del accesorio nuevo más el transporte de urgencia.
