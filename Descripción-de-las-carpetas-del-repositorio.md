Los diferentes archivos que conforman el repositorio se han organizado de tal manera que queden clasificados en carpetas. A continuación, se provee una descripción general de las mismas para facilitar la navegación del repositorio.

**1. R:** En esta carpeta se ubica un archivo de código en R en el cual se crean dos funciones necesarias para la limpieza y el modelaje de datos.  

**2. analysis:** En la carpeta de análisis se encuentran los archivos de código en R que se encargan de la limpieza de datos, las proyecciones demográficas, la creación del modelo y la verificación de que los datos sean consistentes entre sí y con las cifras oficiales. Los códigos incluyen:
- Limpieza a nivel municipal 
- Limpieza a nivel estatal 
- Construcción de tasas a nivel estatal 

**3. data-raw:** La carpeta de datos crudos incluye las diferentes bases de datos en formato csv publicadas por el Conapo, la información detallada sobre estas bases se encuentra en la carpeta de documentos.

**4. data:** En la carpeta de datos se almacenan las bases de datos de formato R producto de los procesos de limpieza y modelación que se realiza con los códigos contenidos en la carpeta de análisis. Las diferentes bases de datos son posibles combinaciones de las siguientes características:

- Variables demográfica
  - Número de habitantes (población)  
  - Número de nacimientos 
  - Número de muertes 
  
- Niveles para desagregado 
  - Estatal (incluye datos nacionales) 
  - Municipal 
  - Zona Metropolitana del Valle de México (ZMVM) 
  
- Variables de caracterísitcas personales 
  - Género 
  - Edad
  
**5. documents:** La carpeta de documentos incluye los diccionarios de datos y fichas técnicas de Conapo sobre las bases de datos que son la fuente de información para este proyecto. 
