# Funciones principales:

La versión 1.0 actualmente está diseñada para trabajar desde consola o de un gui construido en java, se espera que la versión final también trabaje bajo Android java nativo.

El primer paso es importar las librerías correspondientes:

`import statistics.StatisticsValues;`

`import statistics.PearsonCoefficient;`

Una vez importada, se crea la instancia necesaria para el análisis:

`StatisticsValues myAnalysis = new StatisticsValues();`

Luego se construyen las variables con los tipos adecuados, en esta versión soporta únicamente Double y List<Double>.

`System.out.println("Lista valores ordenada:");`

`List<Double> myValuesOrdered = myAnalysis.orderedValues(myValues);`

`printValues(myValuesOrdered);`
        
 `List<Double> myQuartiles = myAnalysis.quartile(myValues);`

 `System.out.println("Los cuartiles son :");`

 `printValues(myQuartiles);`
        
 `System.out.println("Percentil Académico 75%: ");`

 `Double myPercentileAc25 = myAnalysis.PercentileR6(myValues, 75);`

 `printDouble("El percentil 75: ", myPercentileAc25);`