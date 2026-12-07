# Herramientas de estadística

Dos aplicaciones web de un solo archivo HTML, sin dependencias ni instalación. Todo el cálculo se hace en el navegador.

- `anova-tukey.html`: ANOVA de un factor con comparaciones por pares de Tukey HSD (Tukey-Kramer si los grupos tienen distinto tamaño), letras de grupos homogéneos, tamaño del efecto y prueba de Levene.
- `test-t.html`: test t de una muestra y de dos muestras. Antes del test aplica Grubbs (valores atípicos), Shapiro-Wilk (normalidad) y Levene (varianzas); elige Student o Welch según corresponda y dibuja el p-valor sobre la distribución t.

Las funciones estadísticas se contrastaron con `scipy`.

## Uso

Abrí cualquiera de los archivos en el navegador, o publicá el repositorio con GitHub Pages.
