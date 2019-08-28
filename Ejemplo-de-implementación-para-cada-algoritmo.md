# Ejemplo de implementación para el protocolo OSPF

Open Shortest Path First es a lo que hace referencia las siglas de este algoritmo, que en español significa "abrir el camino mas corto primero", y es exactamente el enfoque desde la perspectiva de direccionamiento de paquetes que implementa este algoritmo.

![ospf image](http://4.bp.blogspot.com/-y-o8P-9oNSc/UHW9d4W_8_I/AAAAAAAAAbw/CloE_V7yguc/s1600/2.jpg)

En la imagen de arriba tenemos un ejemplo donde están varios routers conectados, OSPF busca la ruta más corta para llegar de un punto a otro(en el caso de la imagen entre R2 Y R3) con ayuda del famoso algoritmo de recorrido de grafos llamado Dijkstra. La implementación de este algoritmo se logra gracias a que cada router tiene la informacion necesaria de todos los demas routers de la red, tal como la información de los routers a los que se conecta cada router, por ejemplo: R1 aunque no este conectado directamente a R5 puede saber a que routers se conecta éste gracias a R2 ó R4 que dieron a conocer la información a R1 mediante una estrategia de propagación ejecutada previamente.


