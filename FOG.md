#### Instalación
Seguindo as instruccións da wiki configurouse o sistema operativo da raspberry e instalouse o software necesario para convertila nun nodo FOG.

- IP Raspberry
<img width="576" alt="imagen" src="https://github.com/user-attachments/assets/46199919-42a2-49fb-afd2-8312365394b3" />

- Mosquitto
<img width="575" alt="imagen" src="https://github.com/user-attachments/assets/8b5a7551-edcd-4dba-9b86-1d3232000490" />

- Node-RED
<img width="550" alt="imagen" src="https://github.com/user-attachments/assets/2a75f95f-a34a-40b3-886a-9afe103dc122" />

#### Recollida de datos
Para a visualización da recollida de datos dentro do nodo FOG creouse un novo fluxo dentro do Node-RED donde se mostran todos os tópicos nos que publican os sensores:

<img width="1024" alt="imagen" src="https://github.com/user-attachments/assets/ddd2e2be-3e89-4b4d-88a2-c2f0a3dc5f2f" />


#### Dashboard
Para este apartado empregouse o mesmo dashboard que na práctica anterior posto que a funcionalidade requerida era a mesma.

<img width="226" alt="imagen" src="https://github.com/user-attachments/assets/2276aba8-a7f5-4aa0-a02f-00d9e70ec3e9" />

#### Conexión cloudlet/FOG
Para acadar este comportamento realizouse a seguinte modificación na función correspondente á reconexión:
```c
#define BROKER_FOG "172.16.10.133"
#define BROKER_CLOUDLET "172.16.10.112"
#define MAX_INTENTOS 5

void reconnect() {
  int intentos_fog = 0;
  char* broker = "";

  while (!client.connected()) {
    if (intentos_fog < MAX_INTENTOS) {
      broker = BROKER_FOG;
      intentos_fog++;
    } else {
      broker = BROKER_CLOUDLET;
    }

    // Código conexión co servidor
  }
}
```
Deste xeito realizanse un número preestablecido de intentos sobre o nodo FOG e no caso de que non fora accesible intentarase conectar co Cloudlet. Posto que se supón que o Cloudlet debería estar sempre dispoñible, o número de intentos que se realizará contra este é ilimitado. 