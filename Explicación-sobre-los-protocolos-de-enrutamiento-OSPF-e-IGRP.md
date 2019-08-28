## Protocolo OSPF
	El protocolo OSPF (Open Shortest Path First - abrir primero la trayectoria más corta), fue definido en RFC 2328, este es un IGP (Internal Gateway Protocol) que se utiliza para llevar a cabo la distribución de información de ruteo dentro de un sistema autónomo. CISCO (2005)
OSPF es un protocolo de encaminamiento interior en redes TCP/IP.
Este protocolo reconoce tres tipos de conexiones y redes:
1.	Líneas punto a punto entre dos dispositivos.
2.	Redes multiacceso con difusión (la mayoría de redes LAN).
3.	Redes multiacceso sin difusión (la mayoría de redes WAN).
### **Algoritmo de la Trayectoria más Corta Primero**
OSPF utiliza un algoritmo de trayectoria más corta primero, con el fin de construir y calcular la trayectoria más corta a todos los destinos que conoce, esta trayectoria es calculada con el algoritmo de Dijkstra, al ser este un algoritmo un tanto complicado, para entender de manera más simplificada el algoritmo, lo veremos en los siguientes pasos:
1.	Al iniciar y debido a cualquier cambio en la información de ruteo, un router genera un anuncio de estado de link. Este anuncio representa la colección de todos los estados de link en ese router.
2.	Todos los routers intercambian estados de link mediante inundación. Cada router que recibe una actualización de estado de link debe almacenar una copia en su base de datos de estados de link y a continuación propagar la actualización a otros routers.
3.	Una vez que la base de datos de cada router está completa, el router calcula un árbol de trayectoria más corta a todos los destinos. El router utiliza el algoritmo Dijkstra para calcular el árbol de trayectoria más corta. Los destinos, el costo asociado y el salto siguiente para alcanzar dichos destinos forman la tabla de IP Routing.
4.	En caso de que no ocurran cambios en la red OSPF, tales como el costo de un link, o el agregado o eliminación de una red, OSPF debería permanecer muy tranquila. Cualquier cambio que ocurra se comunica a través de los paquetes de estado de link, y el algoritmo Dijkstra se recalcula para encontrar la trayectoria más corta.
El algoritmo coloca cada router en la raíz de un árbol y calcula la trayectoria más corta a cada destino basándose en el costo acumulativo necesario para alcanzar ese destino. CISCO (2005)

### **Árbol del trayecto más corto:**
![](https://www.cisco.com/c/dam/en/us/support/docs/ip/open-shortest-path-first-ospf/7039-spf1.gif)

Fuente: CISCO (2005).
### Modo de activación de OSPF en el router
La activación del protocolo OSPF en el router se lleva a cabo mediante los siguientes dos pasos en el modo de configuración:
1.	Activación de un proceso OSPF utilizando el comando router ospf <process-id>.
2.	Asignación de áreas a las interfaces mediante el comando network <network or IP address> <mask> <area-id>.
   * El ID del proceso OSPF es un valor numérico local en el router.
   * El comando network es un modo de asignar una interfaz a determinada área.
   * La máscara se utiliza como acceso directo y ayuda a colocar una lista de interfaces en la misma área con una línea de configuración.
El ID de área es el número de área en el que queremos que esté la interfaz. El id de área puede ser un número entero entre 0 y 4294967295 o puede tomar una forma similar a una dirección de IP A.B.C.D.

## Protocolo IGRP

El protocolo IGRP (Interior Gateway Routing Protocol – protocolo de encaminamiento interior de gateway), fue desarrollado en 1985 para solucionar el conteo de saltos limitado de RIPv1, este es un protocolo de enrutamiento de vector de distancia.
Los protocolos IGRP utilizan el algoritmo de vector – distancia, con el cual se realizan una comparación matemática de las rutas al medir las distancias, dicha información es almacenada en tablas que permiten que los gateways acumulen su tabla de ruteo, intercambiando la información con otros gateways. La información de medida almacenada contiene un conjunto de números que permiten identificar como es buenas una trayectoria, lo que permite a cada gateway comparar los trayectos que escuchó de otros gateways y tomar la decisión de cual utilizar. CISCO (2005) 
Por otra parte, conforme se va propagando la información de enrutamiento por toda la red, los routers realizan las siguientes funciones:
* Identificar nuevos destinos.
* Conocer fallas.
### IGRP utiliza los siguientes parámetros:
* Retraso de Envío: Representa el retraso medio en la red en unidades de 10 microsegundos.
* Ancho de Banda (BandWidth – Bw): Representa la velocidad del enlace, dentro del rango de los 12000 Mbps y 10 Gbps. El valor usado es la inversa del ancho de banda multiplicado por 107.
* Fiabilidad: va de 0 a 255, donde 255 es 100% confiable.
* Distancia administrativa (Load): toma valores de 0 a 255, para un enlace en particular, en este caso el valor máximo (255) es el peor de los casos.
* La fórmula usada para calcular el parámetro de métrica es:
(K1*Ancho de Banda) + (K2*Ancho de Banda)/(256-Distancia) + (K3*Retraso)*(K5/(Fiabilidad + K4)). (Álvarez, 2009)
