Neste apartado recóllense os cambios realizados para introducir uns casos de uso que utilicen IPFS e Smart Contracts para o almacenamento de datos en blockchain no noso proyecto do Semáforo Intelixente. En total, vanse almacenar os datos recollidos de dous sensores: os valores de visibilidade e o seu instante, e datos sobre o número de vehículos que pasan polo semáforo cada hora. Estes datos gárdanse nun fichero chamado "registro.txt".


### Contabilizar vehículos
No primeiro caso de uso, compárase a distancia dun coche nun instante coa distancia no instante anterior, no caso de que o dato máis recente teña un valor maior que o anterior, contabilízase que pasou un vehículo. O obxectivo é saber con esto cantos vehículos pasaron polo semáforo a cada hora do día

<img width="1025" alt="imagen" src="https://github.com/user-attachments/assets/563614a9-2baa-488c-9d77-74e75de47a50" />


### Almacenar datos de visibilidade


Outro caso de uso consiste en recoñecer os momentos de baixa visibilidade. Para esto, cada vez que se reciba un valor de luminosidade, se comproba se este é maior ou menor de un umbral, se o valor é menor, considérase que hai mala visibilidade, e se é maior, a visibilidade é boa. Os datos almacenados son o instante no que a visibilidade comezou a ser mala e o instante no que mellorou, polo que si se reciben varios datos seguidos menores do umbral, sólo se gardará o primeiro. O resultado é que temos un conxunto de instantes nos que a visibilidade pasou de boa  a mala e viceversa

<img width="1030" alt="imagen" src="https://github.com/user-attachments/assets/45a7a7f7-cbd7-4283-8301-b243d08ffb22" />

### Escritura do ficheiro

Empregando a función de "Repetir" existente nos nodos "inject" de Node-RED conseguimos que estes datos obtidos anteriormente se garden nun ficheiro unha vez ao día empregando o seguinte código.

<img width="710" alt="imagen" src="https://github.com/user-attachments/assets/9ccaae23-fd9e-4993-a821-640cbf412c10" />

<img width="1032" alt="imagen" src="https://github.com/user-attachments/assets/f60a7dbc-0e21-49ff-825d-5e9500376ef8" />

Desta forma xérase o arquivo que se subirá a IPFS, tamén de xeito períodico, 1 vez ao día; mediante o seguinte código:

<img width="783" alt="imagen" src="https://github.com/user-attachments/assets/bd482a10-26db-4614-af92-b336b910a892" />

Finalmente co hash proporcionado pola función podemos acceder ao arquivo dentro da rede de IPFS.

<img width="900" alt="imagen" src="https://github.com/user-attachments/assets/ef655c65-cb2e-4114-afd6-52fcfc817992" />
 



