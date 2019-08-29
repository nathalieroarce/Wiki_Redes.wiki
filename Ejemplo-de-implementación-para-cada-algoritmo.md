# Ejemplos de implementación de los protocolos

Antes de comenzar a ver los ejemplos de implementación primero vamos a definir algunas de las características que hacen a un protocolo mejor que otro:

* Ser configurado y administrado más fácilmente.
* Reacciona rápido a los cambios topológicos.
* Ofrece flexibilidad para entornos complejos.
* Posee mecanismos de seguridad efectivos.
* Sea adaptable y escalable.

## Protocolo OSPF

* El protocolo OSPF es abierto al publico, y fue hecho para correr en hardware sin importar su propietario, así por ejemplo si queremos implementar hardware de diferentes fabricantes lo ideal sería utilizar el protocolo OSPF.

* Cuando ocurre un cambio en la topología, ya que OSPF replica la información en cada uno de los routers interconectados esto implica que el protocolo es mucho más pesado y lento que IGRP ya que éste altera la base de datos de todos los routers por lo que se debe considerar su implementación cuando se habla de redes muy grandes o extensas. Sin embargo cabe mencionar que los ingenieros del IETF solucionaron el problema dándole la posibilidad a OSPF de trabajar con múltiples áreas, así, cuando hay un cambio topológico, ese cambio se propaga solamente dentro del área donde ha ocurrido.

* IGRP es flexible en el sentido de configuración y cambios en la topología por lo que en redes de gran tamaño facilita los trabajos de mantenimiento en la topología.

## Protocolo IGRP

* IGRP es utilizado solo con tecnología de Cisco, ya que ellos fueron los que patentaron el protocolo y lo hicieron especializado para correr en hardware de su propiedad por lo que si se quiere implementar IGRP en una red se debe considerar este aspecto.

* Cuando ocurre un cambio en la topología EL protocolo IGRP solo informa a los vecinos conectados directamente por lo que el tiempo de convergencia es menor comparado al tiempo de convergencia del protocolo OSPF, dicho lo anterior, se puede determinar que el algoritmo IGRP se puede implementar en redes más extensas con la seguridad de que el tiempo de convergencia es rápido.

* OSPF es ideal implementarlo en redes bien pensadas o diseñadas ya que se puede convertir en un dolor de cabeza en una red que no ha sido previamente pensada y jerarquizada adecuadamente.

## En resumen la decisión de adoptar IGRP u OSPF en una infraestructura va a depender de múltiples factores...

* Si tengo presupuesto disponible y no tengo problemas en comprar equipamiento más caro: IGRP
* Si en mi red existen dispositivos de múltiples fabricantes: OSPF
* Si lo importante es una red que converga rápido a los cambios: IGRP
* Si lo importante es controlar una infraestructura muy grande, aún cuando requiera mayor planificación y diseño: OSPF








