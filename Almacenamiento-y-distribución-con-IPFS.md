En este apartado se recogen los cambios realizados para introducir un caso de uso que utilice IPFS y Smart Contracts para el almacenamiento de datos en blockchain en nuestro proyecto de Semáforo Inteligente. En total, se van a almacenar dos de los datos recogidos de sensores: los valores de visibilidad y su instante, y datos sobre el número de coches que han pasado por el semáforo. Estos datos se guardan y almacenan en un archivo "registro.txt".


### Contabilizar coches
Para este primer caso de uso lo que se hace es comprobar el valor del sensor de distancia y si es menor que el límite, lo que se hace es contabilizar un coche para el período de tiempo en el que se encuentra.

### Almacenar datos de visibilidad


