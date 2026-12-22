# Release 2 · CFD del Noctua en el radio RMS

Se modeló un paso periódico de la cascada lineal en el sistema relativo al álabe. El objetivo es estimar la carga de la sección en el punto de diseño. Las tres simulaciones corresponden al mismo régimen. Se varió la resolución espacial para estudiar su influencia.

## 4. Modelo de turbulencia y tratamiento de pared

Se empleó RANS estacionario incompresible con k–ω SST para representar la capa límite y los gradientes adversos de presión. El perfil se modeló como pared fija sin deslizamiento con funciones de pared. Se configuraron dos capas de inflación con razón de crecimiento 1,2. Se impuso periodicidad en Y, simetría en Z, velocidad relativa de entrada (1,824, 8,876, 0) m/s y presión manométrica de salida de 0 Pa.

![Medium mesh • Y-plus A](figures/yplus_a.webp)
![Medium mesh • Y-plus B](figures/yplus_b.webp)

En la malla intermedia predominan visualmente valores de y⁺ inferiores a 5, con máximos locales próximos al extremo de la escala (7,61). Parte del perfil cae en la región de transición entre la subcapa viscosa y la región logarítmica. No se acredita una resolución uniforme hasta y⁺ ≈ 1. La predicción de fricción es sensible al tratamiento de pared. Con una cuerda de 11,88 mm, velocidad relativa de entrada de 9,06 m/s y viscosidad cinemática de 1,529·10⁻⁵ m²/s, el Reynolds de entrada ronda 7.000. El modelo empleado no caracteriza explícitamente la transición laminar-turbulenta, una limitación relevante a este Reynolds.

## 5. Sensibilidad a la discretización

| Mesh | Cells | Nodes | Mean non-orthogonality [°] | Max [°] |
|---|---:|---:|---:|---:|
| Coarse | 43,300 | 50,700 | 3.34 | 70.33 |
| Medium | 87,400 | 101,400 | 2.48 | 75.90 |
| Fine | 168,700 | 194,500 | 1.85 | 79.78 |

La no ortogonalidad media disminuye y el máximo local aumenta. Con el criterio bidimensional de C2, h ∝ N⁻¹ᐟ², las relaciones efectivas son 1,421 y 1,389. Se utilizan recuentos redondeados y se supone una discretización transversal comparable.

![Monitor histories](figures/monitors.png)

Para las iteraciones 801–1000, el coeficiente de variación de las fuerzas X e Y y del salto de presión es inferior al 0,45 % en todos los casos. Los residuos de presión finales son 0,00661, 0,0108 y 0,0885 respectivamente. Ningún caso satisface la tolerancia de 10⁻⁶. El bajo nivel de fluctuación de los monitores no garantiza convergencia de las ecuaciones.

El cociente R = (Fine − Medium)/(Medium − Coarse) cambia de signo respecto a una secuencia monótona. Para presión, R = −0,662. Se descarta ajustar un orden observado monótono. Como diagnóstico de dos mallas se calcula GCI = 100 Fs |(Fine − Medium)/Fine| / (rᵖ − 1), con Fs = 3, r = √(168700/87400) y orden supuesto p = 2.

| Quantity | R | Conditional fine GCI [%] |
|---|---:|---:|
| Static pressure rise | −0.662 | 66.86 |
| Axial force | −0.621 | 59.92 |
| Tangential force | −1.099 | 36.04 |
| Static efficiency | −0.428 | 27.72 |

Los índices dependen del orden supuesto. El cambio de sentido de los resultados y el error iterativo sin acotar impiden interpretar estos porcentajes como cotas verificadas. No se demuestra independencia de malla.

## 6. Postprocesado y prestaciones en el punto de diseño

![Relative velocity magnitude · Medium](figures/velocity.webp)
![Gauge pressure · Medium](figures/pressure.webp)

Los campos de la malla intermedia en la iteración 1000 muestran aceleración local en el extradós coincidente con una depresión, sobrepresión cerca del borde de ataque y una estela de menor velocidad aguas abajo. La repetición de la estela es compatible con la periodicidad del dominio.

| Mesh | Δp [Pa] | Fx [mN] | Fy [mN] | Hydraulic power [mW] | Mechanical power [mW] | Static efficiency [%] |
|---|---:|---:|---:|---:|---:|---:|
| Coarse | 9.755 | −8.048 | 3.338 | 14.74 | 29.63 | 49.74 |
| Medium | 13.171 | −10.766 | 3.674 | 19.90 | 32.61 | 61.02 |
| Fine | 10.909 | −9.079 | 3.304 | 16.48 | 29.33 | 56.19 |

Se usa Δp = −p̄entrada, Q = 0,02958 × 0,028 × 1,824 ≈ 0,001511 m³/s por paso y η = Δp Q / (8,876 |Fy|). Las fuerzas y presiones representan medias de las últimas 200 iteraciones. El salto de presión disminuye un 17,17 % al pasar de Medium a Fine. Se comunica el resultado de Fine como estimación de la sección RMS sujeta a sensibilidad de malla. La muestra disponible cubre un solo caudal y no permite obtener una curva CFD de prestaciones ni validar el ventilador completo.

## Reproducibilidad

Ejecutar CFD_RMS_Final.ipynb junto a Resultados.zip, sin extraer el ZIP interior. Se incluyen nueve históricos CSV originales y las salidas calculadas. Referencias metodológicas del curso DFA: C2 Boundary layer and GCI y C3 Aerodynamics of airfoil in a 2D cascade.
