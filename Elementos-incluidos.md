# Funciones incluidas en la librería

**Análisis de variables cuantitativas:**

El análisis de variables cuantitativas posee las siguientes funciones, tanto descriptivo como estudio de medidas de tendencia central, de posición y relación.

* **orderedValues**: devuelve una lista ordenada de datos en forma ascendente
* **PercentileR6**: o percentil académico, normalmente utilizado en los cursos de estadística básica.
* **PercentileR7**: utilizado en las hojas de cáculo como Excel y Calc.
* **PercentileR8**: utilizado en programas como Maple-7.
* **aritmethicMean**: Calcula la media aritmética.
* **sumSquareValue**: Calcula la suma de los valores cuadrados de los datos ingresados.
* **weightedMean**: Calcula la media ponderada dado los datos de la muestra y la matriz de pesos.
* **minValue**: Calcula el valor mínimo del conjunto de datos.
* **maxValue**: Calcula el valor máximo del conjunto de datos.
* **firstQuartile**: Calcula el valor del primer cuartil.
* **secondQuartile**: Calcula el valor del segundo cuartil.
* **thirdQuartile**: Calcula el valor del cuarto cuartil.
* **quartile**: Devuelve una lista con los valores de los 4 cuartiles.
* **dataRange**: Calcula el recorrido de todos los datos.
* **medianValue**: devuelve el valor de la mediana, es equivalente al segundo cuartil.
* **standardDesviationSigma**: devuelve el valor de la desviación estándar para una distribución.
* **standardDesviationNormal**: devuelve el valor de la desviación estándar para una muestra.
* **varianceDesviationSigma**: devuelve el valor de la variancia para una distribución.
* **varianceDesviationNormal**: devuelve el valor de la variancia para una muestra.
* **variationCoefficientSigma**: devuelve el valor del coeficiente de variación para una distribución.
* **variationCoefficientNormal**: devuelve el valor del coeficiente de variación para una muestra.
* **normalizedValue**: devuelve el valor normal (x - promedio) / desviación estándar
* **normalizedListOfData**: devuelve una lista con los valores normalizados conociendo media y desviación estándar
* **normalizedListTStudend**: devuelve la lista normalizada utilizando los valores de la muestra.

**Coeficiente de Pearson:**

Medida de relación entre dos variables cuantitativas.

* **covarianceXY**: devuelve la covariancia de dos variables cuantitativas.
* **pearsonSigmaXY**: devuelve el valor del coeficiente de Pearson para una distribución de dos variables cuantitativas.
* **pearsonNormalXY**: devuelve el valor del coeficiente de Pearson para una muestra de dos variables cuantitativas.
* **sumValueXY**: devuelve la suma de los productos de dos variables cuantitativas.

**Valores de Frecuencia:**

La frecuencia es el número de veces que un dato se repite ya sea dentro de un intervalo de clase para las variables cuantitativas como en una categoría para las variables cualitativas, por lo tanto la librería debe devolver los elementos necesarios para confeccionar tablas de diferente tipo según la naturaleza de las variables.

* **inferiorLimitClass**: devuelve los límites inferiores de un intervalo de clase.
* **superiorLimitClass**: devuelve los límites superiores de un intervalo de clase.
* **quantitativeVariableFrequency**: devuelve los valores de la frecuencia para cada intervalo de clase.
* **classRange**: calcula la amplitud de cada intervalo de clase, cuando el usuario ingresa el número de clases deseada.
* **qualitativeVariableClass**: devuelve las categorías que se utilizarán para clasificar las observaciones de las variables cualitativas.
* **qualitativeVariableFrequency**: devuelve la frecuencia de cada una de las categorías de las variables cualitativas.
* **totalNumberOfValues**: devuelve en número de datos de un vector o lista.
* **numberOfRowsMatrix**: devuelve en número de filas de una matriz de contingencia.
* **numberOfColumnMatrix**: devuelve el núemro de columnas de una matriz de contingencia.
* **contingencyMatrixFrequency**: devuelve las entradas de una tabla de contingencia en forma de matriz.
* **sumOfRowsContingencyMatrix**: devuelve una lista con la suma de cada fila de la matriz de la tabla contingencia.
* **sumOfColumnsContingencyMatrix**: devuelve una lista con la suma de cada columna de la matriz de la tabla contingencia.
* **squareChiIndexContingencyMatrix**: devuelve la matriz de índices de asociación del coeficiente de chi-cuadrado de dos conjuntos de variables cualitativas.
* **squareChiIndexContingency**: devuelve índice del coeficiente de chi-cuadrado de dos conjuntos de variables cualitativas.
* **pearsonCoefficientOfContingency**: devuelve el coeficiente de Pearson de dos conjuntos de variables cualitativas.
* **chuprovCoefficientOfContingency**: devuelve el coeficiente de Chuprov de dos conjuntos de variables cualitativas.
