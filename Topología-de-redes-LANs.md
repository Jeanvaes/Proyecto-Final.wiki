# Introducción:

Este proyecto final busca que el estudiante ponga en práctica todos los conceptos adquiridos durante la asignatura y fortalezca sus habilidades de resolución de problemas e investigación, configuración e implementación de redes y tecnologías LAN e interconexión utilizando la sala de redes emulada en Packet Tracer.

## Topología:

![image](https://user-images.githubusercontent.com/84819474/198900711-0e3c394e-962e-4da4-8100-8a0ba95c8fb3.png)

# Procedimiento:

## 1. Comunicación entre los usuarios de la misma VLAN en la red “Campus”:

![image](https://user-images.githubusercontent.com/84819474/198795039-93d7892d-c06c-4d12-8e09-a588633c43a2.png)
![image](https://user-images.githubusercontent.com/84819474/198794882-29abcc0d-6926-461c-af5d-62d9bf69e28a.png)
![image](https://user-images.githubusercontent.com/84819474/198794979-9f9aa36d-a2dc-4f20-839a-f11fab7ec21f.png)
![image](https://user-images.githubusercontent.com/84819474/198893306-63488f13-7e14-42de-8349-40ad8a93ae96.png)

## 2. Comunicación entre los usuarios pertenecientes a VLANs diferentes en la red “Campus":

![image](https://user-images.githubusercontent.com/84819474/198893627-8e1ea30d-e7d5-46d0-bf0a-f5ee9980c34e.png)
![image](https://user-images.githubusercontent.com/84819474/198893596-362c8c2f-0a14-4ede-85fd-acf8b4d53e43.png)
![image](https://user-images.githubusercontent.com/84819474/198893614-4d0ab8a7-f9cd-4ac5-8af1-204011232232.png)
![image](https://user-images.githubusercontent.com/84819474/198893231-b7caf575-d54b-4783-a8e7-f8e0a9168093.png)

## 3. PVRST y 802.1Q trunking en las LAN:

Lo que se busca al implementar el per-VLAN rapid spanning tree (PVRST) [1] es una convinación entre per-VLAN spanning tree (PVST) y Rapid Spanning Tree Protocol (RSTP) [2] es crear un numero de conexiones redundantes de modo tal que si una dirección activa se cae estas se activen y la topología de red se pueda volver a configurar de manera adecuada. El RSTP especificado en IEEE 802.1w tiene entre sus puntos fuertes el echo de que reduce significativamente el tiempo de convergencia entre el cambio de topologías.  

![image](https://user-images.githubusercontent.com/84819474/198896643-5d05cc16-d124-466b-8fad-ec480aa5bcb1.png)

Para la parte de trunking encapsulación operativa 802.1Q [3] optamos por configurar las interfaces Fa 0/2, Fa 0/3 y Fa 0/4 de esta manera estos puertos podrán ser utilizados por las vlan (1) default, (20) Estudiantes, (35) Biblioteca,(40) CuerpoDocente/Personal y (55) ServicioTecnico de manera que puedan comunicarse los computadores de la misma vlan sin importar si están en distintos switches, esto como se ve en la imagen gracias al comando _show interfaces trunk_ [4]:
![image](https://user-images.githubusercontent.com/84819474/198897639-854fc355-b701-49e3-9f5a-dd4a4bc75a89.png)

Igualmente para el caso de la red de oficinas los puertos trukados son los Gig1/0/1 y Gig1/0/2 para las vlans (1) default, (5) Wireless-Clients y (200)  WLC-management

![image](https://user-images.githubusercontent.com/84819474/198899388-2ea68a8a-07c6-4332-840d-91817258301f.png)

## 4. Enrutamiento RIPv2 en las interfaces de routers:

Se configuró en todos los routers el enrutamiento RIPv2 con el objetivo de que cada router conozca las direcciones IP de los dispositivos conectados a este como de los dispositivos que estén conectados a otros routers.

Los comandos a usar para configurar RIPv2 en cada router son:

- R1>enable
- R1#configure terminal
- R1(config)#router rip
- R1(config-router)#version 2
- R1(config-router)#no auto-summary
- R1(config-router)#network [ip], donde en el campo [ip] lo reemplazamos por las direcciones ip que conoce el router que estemos configurando

Finalmente guardamos los cambios con el comando “copy running-config startup-config”

## 5. Direcciones IP de las interfaces de red de los nodos terminales con el protocolo DHCP:

### Red “Campus” 191.50+X.0.0/16:

Para dividir las redes nos basamos en la siguiente tabla de asignaciones de VLANs:

![image](https://user-images.githubusercontent.com/99001433/198906752-6e41ab32-2c2d-4c3d-8eff-77111f88d971.png)

Dado el espacio de direcciones IP 191.51.0.0/16, planteamos una división de redes de tal forma que cada subred cuente con 254 clientes.

- El espacio de red nos indica que 16 bits son usados para la porción de red, lo que significa que la máscara de subred original es 255.255.0.0.
- Primero pasamos el número de hosts (254) a binario, teniendo 11111110, al ser 8 bits los necesarios para representar el número 254 tenemos que reservar 8 bits para el host
- Para crear la nueva máscara de subred representamos los últimos 8 bits con ceros ya que es la porción del host de la dirección IP, y los 8 bits anteriores a estos los reemplazamos por unos, siendo esta la porción de las VLANs. Teniendo así como máscara de subred 255.255.255.0.
- Podemos calcular la cantidad de subredes disponibles con este espacio de red usando la operación 2^8 = 256; para el caso de los hosts, mediante la operación 2^8-2 podemos ver que cada VLAN puede tener hasta 254 hosts.

Teniendo así los siguientes espacios para las VLANs a utilizar:

- 191.51.0.0 - 191.51.0.255
- 191.51.1.0 - 191.51.1.255
- 191.51.2.0 - 191.51.2.255
- ...

### WAN 12.130.2+X.0/24:

Dado el espacio de direcciones IP 12.130.3.0/24, planteamos una división de redes de tal forma que cada subred cuente con 2 clientes.

- El espacio de red nos indica que 24 bits son usados para la porción de red, lo que significa que la máscara de subred original es 255.255.255.0.
- Primero pasamos el número de hosts (2) a binario, teniendo 10, al ser 2 bits los necesarios para representar el número 2 tenemos que reservar 2 bits para el host
- Para crear la nueva máscara de subred representamos los últimos 2 bits con ceros ya que es la porción del host de la dirección IP, y los 6 bits anteriores a estos los reemplazamos por unos, siendo esta la porción de las VLANs. Teniendo así como máscara de subred 255.255.255.11111100 o 255.255.255.252.
- Podemos calcular la cantidad de subredes disponibles con este espacio de red usando la operación 2^6 = 64; para el caso de los hosts, mediante la operación 2^2-2 podemos ver que cada VLAN puede tener hasta 2 hosts.

Teniendo así los siguientes espacios para las VLANs a utilizar:

- 12.130.3.0 - 12.130.3.3
- 12.130.3.4 - 12.130.3.7
- 12.130.3.8 - 12.130.3.11
- ...

### LAN de servidores 209.175.100+X.0/24:

Dado el espacio de direcciones IP 209.175.101.0/24, planteamos una división de redes de tal forma que cada VLAN cuente con 30 clientes mínimo.

- El espacio de red nos indica que 24 bits son usados para la porción de red, lo que significa que la máscara de subred original es 255.255.255.0.
- Primero pasamos el número de hosts (30) a binario, teniendo 11110, al ser 5 bits los necesarios para representar el número 30 tenemos que reservar 5 bits para el host
- Para crear la nueva máscara de subred representamos los últimos 5 bits con ceros ya que es la porción del host de la dirección IP, y los 3 bits anteriores a estos los reemplazamos por unos. Teniendo así como máscara de subred 255.255.255.11100000 o 255.255.224.0.
- Podemos calcular la cantidad de subredes disponibles con este espacio de red usando la operación 2^3 = 8; para el caso de los hosts, mediante la operación 2^5-2 podemos ver que cada VLAN puede tener hasta 30 hosts.

Teniendo así los siguientes espacios para las VLANs a utilizar:

- 209.175.101.0 - 209.175.101.31
- 209.175.101.32 - 209.175.101.63
- 209.175.101.64 - 209.175.101.95
- ...

## 6. Configuración de las LANs:

Para la LAN ‘Mi casa “Inteligente”’, se tuvo en cuenta la información de la siguiente tabla para su configuración:

![image](https://user-images.githubusercontent.com/99001433/198913054-5bbd0a17-499f-4684-be07-38aef348e633.png)

Donde todos los dispositivos IoT se conectan a un Home Gateway de forma inalámbrica con el protocolo DHCP, en cada uno de los dispositivos IoT se configura el servidor IoT donde se coloca la dirección IP del home gateway y un PC conectado por cable de cobre directo.

Mientras que para la WLAN “Oficinas” se tuvo en cuenta la siguiente tabla para realizar la configuración:

![image](https://user-images.githubusercontent.com/99001433/198913078-35bec8b0-2f30-47e1-8151-2aef98b4263a.png)

Donde existen 2 VLANs: (VLAN 5: 192.168.6.0/24) y (VLAN 200: 192.168.201.0/24).

El procedimiento realizado para dichas configuraciones consistió en crear una interfaz y una WAN donde se configura esta interfaz, el protocolo DHCP, las VLANs, la máscara de red, la dirección IP, el default gateway.

Así mismo se crea un grupo de dispositivos pertenecientes a la VLAN 5 conectados a un Access Point, siendo estos 3 laptops, 1 tablet y 1 smartphone.

## 7. Acceso a la pagina web:

Para crear poder acceder a una página web desde cualquier red de la topología, se creó un Servidor Web en la red “Servidores” donde se alojan los componentes HTTP que permiten el funcionamiento de la página, (en este caso archivos html y css), de igual manera se configura un Servidor DNS que sirve para traducir la URL de la página la cual es [www.jedielui.net](http://www.jedielui.net/), ingresada en cualquier navegador a la dirección IP del Servidor Web, que es 209.175.101.2.

Podemos comprobar el acceso a la página ingresando la URL de la página web en el navegador de cualquier dispositivo (en este caso, el PC3 de la red "Campus", el Smartphone de la red 'Mi casa "Inteligente"' y el Admin PC de la red "Oficinas"):

![image](https://user-images.githubusercontent.com/99001433/198930230-b5db8a6c-0e4e-4a55-9167-8cae9c7325f3.png)

![image](https://user-images.githubusercontent.com/99001433/198930647-d799b321-3ce8-4f1f-bb95-07dbc3a3c7bf.png)

![image](https://user-images.githubusercontent.com/99001433/198930955-bae5676f-dd6d-42bd-a857-68d276e89ba0.png)

## 8. Conexión a la Interfaz grafica IoT desde los nodos terminales:

Debido a un error, sólo es posible acceder a la interfaz de gestión de dispositivos IoT desde la red ‘Mi casa “Inteligente”’ y no desde las otras redes, posiblemente debido a que la dirección del Home Gateway que debe ser pública, el programa la toma como privada al acceder desde otra red y no permite su conexión.

Podemos ver en las siguientes imágenes como desde el PC0 de la red ‘Mi casa “Inteligente”’ se puede acceder a la interfaz:

![image](https://user-images.githubusercontent.com/99001433/198932330-51aca32c-32a4-437f-98c8-fbc9eb37711f.png)

![image](https://user-images.githubusercontent.com/99001433/198932367-d5dec609-e05b-4c61-aea6-3c8d84a5479c.png)

Mientras que desde el PC1 de la red “Campus” no es posible acceder:

![image](https://user-images.githubusercontent.com/99001433/198932403-6ef3109b-a7ba-4069-8d8c-5c24e0dc253d.png)

![image](https://user-images.githubusercontent.com/99001433/198932417-df5183c9-1dbe-4984-b0a5-d39d6bbe8c04.png)

## 9. Los PCs de la red “Campus” deben correr un script cliente:

Script Cliente desde el PC15:

![image](https://user-images.githubusercontent.com/84819474/198901836-7a175dde-ca01-4aac-9170-cb1149aafd65.png)

Servidor:

![image](https://user-images.githubusercontent.com/84819474/198901849-07af8093-30fd-4ddf-b07a-e8aa1b345fc6.png)

## 10. Tabla de Direccionamiento

**Archivos de Configuración Dispositivos de Red:**

R1: [R1_running-config.txt](https://github.com/Jeanvaes/Proyecto-Final/files/9896956/R1_running-config.txt)

R2: [R2_running-config.txt](https://github.com/Jeanvaes/Proyecto-Final/files/9896957/R2_running-config.txt)

Router1: [Router1_running-config.txt](https://github.com/Jeanvaes/Proyecto-Final/files/9896958/Router1_running-config.txt)

SW-1: [SW-1_running-config.txt](https://github.com/Jeanvaes/Proyecto-Final/files/9896959/SW-1_running-config.txt)

Switch0: [Switch0_running-config.txt](https://github.com/Jeanvaes/Proyecto-Final/files/9896960/Switch0_running-config.txt)

Switch1: [Switch1_running-config.txt](https://github.com/Jeanvaes/Proyecto-Final/files/9896961/Switch1_running-config.txt)

Switch2: [Switch2_running-config.txt](https://github.com/Jeanvaes/Proyecto-Final/files/9896962/Switch2_running-config.txt)

Switch3: [Switch3_running-config.txt](https://github.com/Jeanvaes/Proyecto-Final/files/9896963/Switch3_running-config.txt)

Switch4: [Switch4_running-config.txt](https://github.com/Jeanvaes/Proyecto-Final/files/9896964/Switch4_running-config.txt)

**Tabla de Direccionamiento:**

![image](https://user-images.githubusercontent.com/84819474/198903917-58575127-d16c-471a-b006-04e7a479cc2c.png)

# Análisis de Trafico:

**Desde el servidor web hasta los nodos terminales:**


![image](https://user-images.githubusercontent.com/84819474/198946441-0ae2fd05-c267-4742-a2ae-28219560144a.png)
![image](https://user-images.githubusercontent.com/84819474/198946704-94c8ef20-02c5-4212-b900-6120030b0e7a.png)
![image](https://user-images.githubusercontent.com/84819474/198946824-b32c3c57-650d-468f-8a8d-cb0e33f61ae2.png)
![image](https://user-images.githubusercontent.com/84819474/198946984-1e28a666-5519-455d-85fe-8161f0dd4edf.png)

**Desde los nodos terminales hasta los dispositivos IoT:**

![image](https://user-images.githubusercontent.com/84819474/198948306-e01ed3dc-8788-4bfb-b3ed-2a1ef30e9aac.png)
![image](https://user-images.githubusercontent.com/84819474/198948351-b085c499-cc9a-40c0-91e9-4f3cfc70d0a7.png)
![image](https://user-images.githubusercontent.com/84819474/198948373-79ad85cb-3c6e-4a69-b3cb-6d82c3c3bef7.png)
![image](https://user-images.githubusercontent.com/84819474/198948390-c1167a6e-a960-4710-a6e5-3613293a5d0a.png)

**Flujo entre los paquetes Users y Server de las redes Campus y Servidores respectivamente:**

![image](https://user-images.githubusercontent.com/84819474/198949479-872ffa8f-83b6-488b-98dd-4eaca871b341.png)
![image](https://user-images.githubusercontent.com/84819474/198949491-e1892830-41ec-495e-a424-4c15d8b32a55.png)
![image](https://user-images.githubusercontent.com/84819474/198949501-a66edb86-5cd4-4152-9d95-4d43835190a6.png)
![image](https://user-images.githubusercontent.com/84819474/198949516-17686ce0-1162-4451-9f01-0f44ec64cf41.png)

Para este laboratorio presentamos ciertas dificultades con la configuración tanto de la red de Mi Casa como con la de oficinas. Esto seguramente por que poseían una distribución de red que no frecuentamos mucho a lo largo del semestre. En el caso de la primera red, la de nuestra casa inteligente, tenia un tipo de res (Privada/Publica) distinto al resto de red global, por tanto Cisco no estaba permitiendo que pudiéramos controlar los dispositivos inteligentes (IoT? a través de cualquier dispositivo en la red. Por otro lado, tuvimos una variedad de problemas con la creación de las vlan del área de oficinas ya que si bien teníamos las dos vlan creadas de manera efectiva al momento de conectar los dispositivos estos tomaban datos de las dos vlan por medio del DHCP.

# Conclusión:

Para finalizar, pudimos darnos cuenta a través de este laboratorio el manejo optimo de red. utilizamos todos los tipos de topología que usamos a lo largo del semestre para crear una red compleja que funciona de manera optima y desde la cual podemos hacer uso de todos los dispositivos de red, adicionalmente pudimos crear una pagina web accesible desde todos los nodos terminales.

# Referencias: 

[1] CommScope. "PVRST compatibility". CommScope. https://docs.commscope.com/bundle/fastiron-08090-l2guide/page/GUID-7809E941-B953-4ABC-AA18-C6D46EC021C0.html (Accedido: Oct. 25, 2022)

[2] Cisco. "Understanding Rapid Spanning Tree Protocol (802.1w)". Cisco. https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/24062-146.html (Accedido: Oct. 25, 2022)

[3] L. Fernández. "Así puedes configurar un enlace trunk en un switch gestionable". Redes Zone. https://www.redeszone.net/tutoriales/redes-cable/configurar-enlace-troncal-switch/ (Accedido: Oct. 25, 2022)

[4] O. Gerometta. "Verificación de enlaces troncales en switches Catalyst". Mis Libros de Networking. http://librosnetworking.blogspot.com/2018/09/verificacion-de-enlaces-troncales-en.html (Accedido: Oct. 25, 2022)

