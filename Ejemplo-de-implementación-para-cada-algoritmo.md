# Ejemplo de implementación para el protocolo OSPF

Open Shortest Path First es a lo que hace referencia las siglas de este algoritmo, que en español significa "abrir el camino mas corto primero", y es exactamente el enfoque desde la perspectiva de direccionamiento de paquetes que implementa este algoritmo.

![ospf image](http://4.bp.blogspot.com/-y-o8P-9oNSc/UHW9d4W_8_I/AAAAAAAAAbw/CloE_V7yguc/s1600/2.jpg)

En la imagen de arriba tenemos un ejemplo donde están varios routers conectados, OSPF busca la ruta más corta para llegar de un punto a otro(en el caso de la imagen entre R2 Y R3) con ayuda del famoso algoritmo de recorrido de grafos llamado Dijkstra. La implementación de este algoritmo se logra gracias a que cada router tiene la informacion necesaria de todos los demas routers de la red, tal como la información de los routers a los que se conecta cada router, por ejemplo: R1 aunque no este conectado directamente a R5 puede saber a que routers se conecta éste gracias a R2 ó R4 que dieron a conocer la información a R1 mediante una estrategia de propagación ejecutada previamente.

Leído lo anterior seguramente te surge la pregunta ¿en que momento cada router adquiere la información de los demás routers en la red y como ?. Bueno responderé esa pregunta a continuación.

* En la inicialización y debido a cualquier cambio en la información de ruteo, un router genera un anuncio de estado de link. Este anuncio representa la colección de todos los estados de link en ese router.

* Todos los routers intercambian estados de link mediante inundación. Cada router que recibe
una actualización de estado de link debe almacenar una copia en su base de datos de estados de link y a continuación propagar la actualización a otros routers.

* Una vez que la base de datos de cada router está completa, el router calcula un árbol de
trayectoria más corta a todos los destinos. El router utiliza el algoritmo Dijkstra para calcular
el árbol de trayectoria más corta. Los destinos, el costo asociado y el salto siguiente para
alcanzar dichos destinos forman la tabla de IP Routing.

* En caso de que no ocurran cambios en la red OSPF, tales como el costo de un link, o el
agregado o eliminación de una red, OSPF debería permanecer muy tranquila. Cualquier
cambio que ocurra se comunica a través de los paquetes de estado de link, y el algoritmo
Dijkstra se recalcula para encontrar la trayectoria más corta.

# Ejemplo de implementación para el protocolo IGRP

IGRP (Interior Gateway Routing Protocol) es un protocolo de enrutamiento de pasarela interior de vector de distancia, cabe mencionar que este protocolo se considera obsoleto ya que la versión mejorada es EIGRP el cual salio cómo solucion a ciertas deficiencias que presentaba el protocolo en estudio.

Dicho lo anterior vamos al ejemplo...

