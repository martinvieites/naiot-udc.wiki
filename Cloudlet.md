#### Despregadura do cloudlet

De xeito alternativo ao explicado no tutorial despregouse a arquitectura indicada no cloudlet mediante Docker. Para esto empregouse o seguinte documento docker-compose.yaml:

```yaml
services:
  mosquitto:
    container_name: mosquitto
    image: eclipse-mosquitto
    ports:
      - "1883:1883"
    volumes:
      - ./mosquitto-data:/mosquitto/config
  
  node-red:
    image: nodered/node-red:latest
    environment:
      - TZ=Europe/Madrid
    ports:
      - "1880:1880"
    volumes:
      - node-red-data:/data

volumes:
  node-red-data:
```
Neste defínense 2 contenedores, un correspondente ao broker de mosquitto e outro ao Node-RED. Indicamos os portos necesarios para conectarse desde o exterior (1883 para mosquitto e 1880 para Node-RED) e empregamos o seguinte arquivo de configuración para o broker MQTT:
```
listener 1883
allow_anonymous true
```
Finalmente pódese comprobar como é posible acceder a ambos servicios dende o cloudlet mediante a dirección de localhost e os portos correspondentes.
- Mosquitto
<img width="951" alt="imagen" src="https://github.com/user-attachments/assets/7504b76e-9ccf-478d-9b57-8e988142a96c" />

- Node-RED
<img width="949" alt="imagen" src="https://github.com/user-attachments/assets/f8712357-0d48-4c66-9ec0-c6bd5c1c169e" />

#### Dashboard
Para a creación do dashboard empregáronse 2 selectores para indicar a cor de cada un dos semáforos, un interruptor que activa ou desactiva o zumbador e un botón que inicia a conta atrás para os peóns.

<img width="632" alt="imagen" src="https://github.com/user-attachments/assets/50029d74-d3ea-466c-94a9-b0ec67457350" />

A lóxica presente para os dous semáforos é identica, configurase o selector para que publice no msg.payload o valor correspondente a cada cor do semáforo e este publícase no tópico adecuado para cada un.

<img width="712" alt="imagen" src="https://github.com/user-attachments/assets/76c2ba74-5d78-4c0e-b1cc-9bcdf39ff3c5" />

No caso do zumbador, este actívase cando se detecta que o semáforo dos peóns cambiou a verde, polo que necesitamos publicar un 0 (verde) para que este emita son e calquer outra cor para que deixe de soar. Esto conseguese completando os campos "On payload" e "Off payload".

<img width="708" alt="imagen" src="https://github.com/user-attachments/assets/6b6667ad-f7d9-40dd-9717-abcce7738c1e" />

Finalmente para o caso da conta atrás, tan só é necesario publicar no seu tópico correspondente o payload "start" no seu tópico correspondente. Esto pódese realizar mediante un simple botón.

<img width="709" alt="imagen" src="https://github.com/user-attachments/assets/cfe0d6d4-aae2-42fe-9c8d-cafc39e5fcef" />

#### Código fonte

As modificacións necesarias no código para esta práctica son mínimas. Tan só sería necesario modificar as constantes "ssid" e "password" para que todos os nodos se atopen dentro da misma rede e modificiar a dirección do servidor MQTT para que esta se corresponda coa dirección do cloudlet.