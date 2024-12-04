#### Deseño

O sistema consta dunha serie de semáforos conectado á nube mediante Wi-Fi. Cada semáforo utiliza un ESP32 como cerebro que vai conectado aos sensores: sensor de iluminación, sensor de distancia mediante ultrasons e un butón; e actuadores como son o módulo RTC, o zumbador e os LED da matriz e do módulo de semáforo.

Os usuarios da vía interatúan con este semáforo das seguintes formas:
- O peón pulsa o botón cando quere cruzar, para que este decida cando debe bloquear o paso para os vehículos e abrilo para os peóns.
- O sensor de ultrasons permite que o semáforo traballe de forma máis intelixente e favoreza a fluidez do tráfico, cando un cruce na calzada fai uso de varios semáforos e unha das vías está máis concurrida que as demáis, o tempo que pasa en verde pode ser maior.
- O semáforo emite ademáis señais sonoras cando se atopa en verde para os peóns, facilitando o seu uso para usuarios con problemas visuais.

A conectividade Wi-Fi permite que toda a información de múltiples semáforos sexa almacenada nunha nube donde os administradores teñen aceso centralizado e poden tomar medidas. Os administradores terían aceso á nube mediante un front end accesible de modo remoto

Ademáis, esta nube envía e recibe información de APIs externos. Por exemplo, si o tempo é de 'neboa', o semáforo pode configurarse para que se ilumine de forma intermitente.

![arquitectura_napiot drawio](https://github.com/user-attachments/assets/b003dec7-9d29-49de-ace8-50aebdaebc8a)

#### Implementación

###### Cloud (FlowFuse)

Cando calquera dos sensores presentes no semáforo sufre un cambio no seu estado, a súa correspondente mensaxe desencadea unha acción dentro de FlowFuse. Todos eles publican dentro do tópico correspondente os cambios que se realizan en cada un dos semáforos (vehículos ou peóns).

- Sensor Luminosidade

<img alt="imagen" src="https://github.com/user-attachments/assets/9ce90f76-9ef8-4e61-ac63-0a839b629f6b">

Neste caso, cando se recibe a actualización do valor deste sensor, compárase cun valor establecido que nos indicaría se é de noite ou de día. Posteriormente, modifícanse as variables que almacenan o estado dos semáforos e envíanselle as actualizacións a este mediante MQTT. Finalmente, o semáforo recibe as actualizacións dende o MQTT e actualiza o seu estado, funcionando de xeito convencional cando é de día e poñéndose en ámbar durante a noite. 

- Botón

<img alt="imagen" src="https://github.com/user-attachments/assets/befa6266-1fef-4f85-b4ec-2bee7f116e7f">

Cando se recibe unha pulsación do botón, compróbase que o semáforo dos vehículos se encontra en verde e iníciase a secuencia normal dun semáforo para pasar de verde a vermello. A diferencia dun semáforo real, este non permitiría de novo o paso dos vehículos de xeito automático despois dun tempo, senón que dependeríamos do seguinte sensor para realizar esta acción.

- Sensor de distancia

<img alt="imagen" src="https://github.com/user-attachments/assets/f660e108-c904-413d-bfcf-9d48de8199d5">

Cando o semáforo dos vehículos se atopa cerrado e se detecta a presenza dalgún vehículo esperando, indícaselle ao semáforo que debe iniciar a secuencia para permitir o paso destes. Primeiro envíase a orde de comenzar o temporizador que se mostrará aos peóns e, posteriormente, envíase a mensaxe que establece o semáforo para permitir o paso de vehículos.

###### Nodos IoT (myDevices)

Debido á limitada cantidade de sensores existentes nesta web e á imposibilidade de usar actuadores, integráronse 3 sensores: un sensor de distancia, un pulsador e un sensor de luminosidade. Os dous primeiros sensores utilízanse para detectar a presenza de vehículos ou peóns respectivamente e o sensor de luminosidade utilízase para detectar a noite. Como se mencionou no apartado anterior, cada un destes datos utilízase para modificar o estado actual do semáforo.

###### Integración (MQTT)

A comunicación mediante o broker de MQTT realízase con dúas finalidades: comunicar os sensores coa lóxica presente en FlowFuse e enviar ordes ao semáforo. Aínda que estas últimas se volven a recibir dentro do FlowFuse, decidiuse realizar esta implementación porque nunha implementación real esta comunicación sí que se realizaría mediante MQTT, xa que o semáforo sería un dispositivo remoto e non se atoparía dentro de FlowFuse. 

Utilizáronse 7 tópicos MQTT diferentes para reportar o estado de cada un dos sensores (3), modificar o estado de cada unha das luces do semáforo (2), indicar o nivel de luminosidade (1) e iniciar a conta atrás que indica o tempo restante que teñen os peóns para cruzar (1). Sería tamén posible xuntar os últimos 4 tópicos en solo un, indicando a acción a realizar dentro dun payload en formato JSON, no entanto, escolliuse a primeira opción para simplificar a estructura do fluxo.

#### Dashboard

Implementouse un dashboard con 4 nodos que mostran de forma interactiva os datos de maior interese:

-  Un nodo tipo “gauge”, que mostra o estado actual do semáforo de peóns. Coincide co valor en tempo real deste semáforo, resultado da lóxica implementada dadas as variables medidas. Este nodo conta con 4 estados, aínda que o estado 1 non é necesario utilizalo neste caso. 

| Código | Color |
| ------ | ----- |
| 0      | Verde |
| 1      | Ámbar |
| 2      | Vermello |
| 3      | Apagado |

![imagen](https://github.com/user-attachments/assets/4be54764-9a0a-42da-baac-2067b81cf75d)

- Un nodo tipo “gauge”, que mostra o estado actual do semáforo de coches. Conta igualmente con 4 estados, que indican a acción para executar polos condutores.

![imagen](https://github.com/user-attachments/assets/e8548c2c-3faa-405c-b707-ccaab256cf68)

- Un nodo tipo “gauge” que mostra o tempo restante que ten o peón para cruzar mentres está a luz verde, o contador comeza en 10 (segundos) e vai decrecendo ata chegar a 0.

![imagen](https://github.com/user-attachments/assets/93c8c062-ef97-4b26-890f-af90f749c4c1)

- Un nodo tipo “text” que mostra en formato texto o nivel de intensidade da luz obtida da API de OpenWeathermap. Esta variable só terá valor de alta ou baixa.

![imagen](https://github.com/user-attachments/assets/76f3fa3b-f36d-43a5-9b5c-61e6163a2b7d)

O dashboard resultante é o seguinte:

![imagen](https://github.com/user-attachments/assets/43dde080-d49b-4fa7-b943-2382f6f725cb)

#### Integración Open Weather

Este sistema está integrado ca api de Open Weather Map para acceder a datos meteorolóxicos en tempo real. Esta integración é sinxela, xa que existe un nodo de OpenWeatherMap en Node-RED, sendo necesario aceder a https://home.openweathermap.org/ para obter a API key. Entre as opcións que se proporcionan están a de obter información do clima actual ou obter un pronóstico de 5 días para unha ubicación específica, proporcionando actualizacións de cambios meteorolóxicos cada 10 minutos.

No caso do semáforo intelixente, interésanos obter a información sobre o clima actual da cidade de A Coruña, de forma que dependendo desta, se modifique a intensidade das luces do semáforo (baixa ou alta).

O resultado detallado da resposta do clima actual é:

> * weather: código corto do tempo actual 
> * detail: descrición corta do tempo actual
> * icon: código do icono do tempo para as condicións actuais.
> * tempk: temperatura actual en Kelvin
> * tempc: temperatura actual en Celsius
> * temp_maxc: temperatura máxima en Celsius
> * temp_minc: temperatura mínima en Celsius
> * humidity: valor actual da humidade en %
> * pressure: valor da presión en hPa
> * maxtemp: temperatura máxima en Kelvin
> * mintemp: temperatura mínima en Kelvin
> * windspeed: velocidade do vento en metros por segundo
> * winddirection: dirección do vento en grados meteorolóxicos
> * location: nome da localidade da que se obteñen os datos
> * sunrise: timestamp de cando amanece
> * sunset: timestamp da posta do sol
> * clouds: nubosidade en %
> * description: breve descrición de toda esta información 

Un exemplo da información recibida é:

<img alt="imagen" src="https://github.com/user-attachments/assets/7e97f10f-664b-465e-9c1e-60f418427f41">

En concreto, na nosa solución usaremos únicamente o valor recibido do campo "weather" dado que non hay ningún outro que nos proporcione máis información sobre a visibilidade. Este campo pode ter distintos valores como _Drizzle_, _Thunderstorm_, _Fog_, _Rain_, _Snow_, _Clouds_ o _Clear_. De esta forma, se recibimos "Fog" o "Mist" a intensidade das luces pasará a ser "Alta" e si se recibe calquer outro valor, a intensidade manterase "Baixa".

A implementación en FlowFuse é a seguinte:

![imagen](https://github.com/user-attachments/assets/9c7e2ffd-60c7-47d3-8473-8273c58b3e01)

Como se pode ver na captura, en primeiro lugar úsase un nodo openweathermap de tipo input conectado a un conmutador que compara o valor recibido cos valores indicados arriba. Se coincide cos valores "_Fog_" ou "_Mist_", a variable global "instensidad" establecese cómo "alta", e se establece como "baja" en caso contrario. O seguinte nodo copia o valor da intensidade no payload que se publica despois de 3 segundos no tema devices/es/udc/MUIoT-NAPIoT/SmartTrafficLight/intensity. A espera de 3 segundos realízase a modo de sincronización, para asegurar que o resultado da petición ao API xa está disponible no momento que se publica no topic MQTT
 



