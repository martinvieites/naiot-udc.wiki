Neste apartado recollense os cambios realizados para introducir uns casos de uso que utilicen IPFS e Smart Contracts para o almacenamento de datos en blockchain no noso proyecto do Semáforo Intelixente. En total, vanse a almacenar os datos recollidos de sensores: os valores de visibilidade e o seu instante, e datos sobre o número de vehículos que pasan polo semáforo cada hora. Estos datos gardanse nun fichero que chamado "registro.txt".


### Contabilizar vehículos
No primeiro caso de uso, se compara a distancia dun coche nun instante coa distancia no instante anterior, no caso de que o dato máis recente teña un valor maior que o anterior, se contabilizará que pasou un vehículo. O obxectivo é saber con esto cantos vehículos pasaron polo semáforo a cada hora do día

### Almacenar datos de visibilidade


Os datos cargánse no ficheiro "registro.txt" unha vez ao día. Unha vez feito, reestablécense os valores, e seguen a rexistrarse os datos do seguinte día.


