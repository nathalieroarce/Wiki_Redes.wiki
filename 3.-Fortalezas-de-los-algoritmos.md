## Fortalezas del algoritmo OSPF

* Permite el uso de enlaces punto a punto sin direcciones IP.
* Soporta rutas específicas de hosts, redes y subredes.
* Incluye encaminamiento TOS ("Type of Service"), diseñado para calcular rutas separadas para cada tipo de servicio.
* Puede calcular un conjunto separado de rutas para cada tipo de servicio IP.
* Cuando existen varias rutas a un mismo destino, con idénticos costos, OSPF distribuye el tráfico por ambas rutas de forma equitativa.
* Soporta subredes, esto permite que una única dirección IP  de cualquier clase pueda ser dividida en múltiples subredes de varios tamaños.
* Los enlaces punto a punto entre routers no necesitan una dirección IP a cada extremo, lo que se conoce como redes no numeradas.
## Fortalezas del algoritmo IGRP

* Envía actualizaciones de enrutamiento a intervalos de 90 segundos.
* La versatilidad para manejar automáticamente topologías indefinidas y complejas.
* La escalabilidad para operar en redes de gran tamaño.
* Es ejecutado con éxito en las grandes internetworks, ya que permite una elevada cantidad de routers.