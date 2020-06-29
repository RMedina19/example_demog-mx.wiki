Cualquier persona puede replicar el trabajo de PADeCI, de acuerdo a las necesidades de la persona interesada, es posible acceder a los datos del repositorio de las siguientes maneras: 
- Clonar el repositorio en la computadora
- Descargar los archivos de interés
- Extraer los datos de una base específica directamente desde R con un url de GitHub sin necesidad de descargar archivos, ni el respositorio.

## Ejemplo de uso de los datos (extracción directa con url de GitHub desde R)
1. Seleccionar la base de interés 
El repositorio incluye numerosas bases de datos (más detalles en la sección de análisis en el apartado de descripción de las carpetas). En este caso utilizaremos la base de número de nacimientos anual desagreados por entidad federativa. 

2. Obtener la url para el formato raw de la base de datos 
Una vez seleccionada la base que se utilizará, es necesario abrirla en formato raw y copiar el url que aparece en el navegador. 

<p align="center">
<img src = "https://github.com/PADeCI/demog-mx/blob/master/tutorial_demog1.1.png" alt="logo" width="700"/>
</p> 



<p align="center">
<img src = "https://github.com/PADeCI/demog-mx/blob/master/tutorial_demog2.1.png" alt="logo" width="700"/>
</p> 


3. Importar base de datos directo de la url 
Se usa el siguiente comando para crear el objeto en R que contendrá la base, nótese que utiliza el url de la base tipo raw de GitHub del paso anterior. 

```r
mi_base <- read.csv("https://raw.githubusercontent.com/PADeCI/demog-mx/master/data/Estatal/df_birth_state.csv?token=AMIIVUKSWRAUEVCJQPGC5TK66YVHC")
```
4. Explorar datos
Para una exploración rápida de la base se puede utilizar el comando `head()` y para ver toda la base el comando `View()`. En este ejemplo sería: 

```r
head(mi_base) 
View(mi_base) 
```
A partir de este punto la persona puede decidir qué hacer con los datos y proceder a realizar su propio análisis. 