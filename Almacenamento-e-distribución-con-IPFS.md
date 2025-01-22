Neste apartado recollense os cambios realizados para introducir uns casos de uso que utilicen IPFS e Smart Contracts para o almacenamento de datos en blockchain no noso proyecto do Semáforo Intelixente. En total, vanse a almacenar os datos recollidos de sensores: os valores de visibilidade e o seu instante, e datos sobre o número de vehículos que pasan polo semáforo cada hora. Estos datos gárdanse nun ficheiro que chamado "registro.txt".


### Contabilizar vehículos
Para este primeiro caso de uso o que se fai é comprobar o valor do sensor de distancia respecto o valor límite, e si este valor é menor, contabilizase un coche para a hora na que sucede. De esta forma, terminase tendo o número de vehículos que han circulado polo semáforo para cada hora.

### Almacenar datos de visibilidade


Os datos cargánse no ficheiro "registro.txt" unha vez ó día. Unha vez feito, reestablecense os valores, e seguen a rexistrarse os datos do seguinte día.


