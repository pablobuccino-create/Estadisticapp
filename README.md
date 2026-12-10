# Herramientas Estadísticas para Química Analítica

Seis aplicaciones web de un solo archivo HTML, sin dependencias ni instalación. Todo el cálculo se hace en el navegador.

- `descriptiva.html`: estadística descriptiva de una serie: media, mediana, desviación estándar, RSD, IC 95 % y 99 %, atípicos (Grubbs, Dixon, z-score), normalidad (Shapiro-Wilk), histograma, puntos con IC y caja y bigotes.
- `anova-tukey.html`: ANOVA de un factor con comparaciones por pares de Tukey HSD (Tukey-Kramer si los grupos tienen distinto tamaño), letras de grupos homogéneos, tamaño del efecto y prueba de Levene.
- `test-t.html`: test t de una muestra y de dos muestras. Antes del test aplica Grubbs (valores atípicos), Shapiro-Wilk (normalidad) y Levene (varianzas); elige Student o Welch según corresponda y dibuja el p-valor sobre la distribución t.
- `exactitud.html`: evaluación de veracidad y precisión de métodos de ensayo (ISO/IEC 17025). Depura atípicos (Grubbs, z-score, Dixon) y normalidad (Shapiro-Wilk), con enfoque paramétrico o robusto (mediana y 1,4826·MAD). Caso 1: material de referencia certificado (t o Wilcoxon, χ², z-score de Horwitz, Ic). Caso 2: fortificación, recuperación y Horwitz/HorRat. Caso 3: métodos pareados (t o Wilcoxon sobre D, regresión con IC de pendiente y ordenada, F de Fisher).
- `regresion.html`: regresión lineal analítica según Miller y Miller. Calibración por mínimos cuadrados (errores estándar, IC, ANOVA con falta de ajuste, residuos, interpolación inversa, LD y LC), adiciones estándar, regresión ponderada y regresión robusta (Theil-Sen, Siegel, LMS).
- `incertidumbre.html`: incertidumbre de medición según Eurachem/CITAC (QUAM) y GUM. Modelo con ecuación libre, magnitudes con fuentes tipo A (replicados, s o RSD) y tipo B (certificado, rectangular, triangular, en U, resolución, temperatura-volumen), propagación con coeficientes de sensibilidad numéricos, presupuesto con contribuciones, ν efectivo (Welch-Satterthwaite), diagrama de Ishikawa y validación por Monte Carlo (JCGM 101).

Las funciones estadísticas se contrastaron con `scipy`.

## Uso

Abrí cualquiera de los archivos en el navegador, o publicá el repositorio con GitHub Pages.

## Página del curso

`curso/index.html`: página de Química Analítica I (Generalidades, Teórico, Práctico, Trabajos especiales). El menú Teórico contiene la clase proyectable *Teórico 1 · Principios de la Química Analítica* (`curso/clases/`).
