Para ejemplificar los diferentes algoritmos de enrutamiento se configuró una red sencilla compuesta por cuatro dispositivos finales, dos switches y dos routers, a continuación se especifican las configuraciones de cada uno: 

1. Dispositivos finales 
   * PC0: IP Address: 192.168.1.2, Subnet Mask: 255.255.255.0 y Default Gateway: 192.168.1.1
   * PC1: IP Address: 192.168.1.3, Subnet Mask: 255.255.255.0 y Default Gateway: 192.168.1.1
   * PC2: IP Address: 192.168.2.2, Subnet Mask: 255.255.255.0 y Default Gateway: 192.168.2.1
   * PC3: IP Address: 192.168.2.3, Subnet Mask: 255.255.255.0 y Default Gateway: 192.168.2.1

2. Switches
   * Switch0: IP Address: 192.168.1.0
   * Switch1: IP Address: 192.168.2.0

3. Routers
   * Router0 GigabitEthernet0/0: IP Address 192.168.1.1 y Subnet Mask 255.255.255.0
   * Router0 GigabitEthernet0/1: IP Address 10.12.1.0 y Subnet Mask 255.0.0.0
   * Router1 GigabitEthernet0/0: IP Address 10.12.1.0 y Subnet Mask 255.0.0.0 
   * Router1 GigabitEthernet0/1: IP Address 192.168.2.1 y Subnet Mask 255.255.255.0

### Configuración del algoritmo OSPF
La configuración del enrutamiento OSPF debe realizarse mediante la consola CLI de cada uno de los routers que se encuentra en la red, una vez ahí se deben digitar los siguientes comandos:

`
Router>en                                                                                                                                                                                                                                             
Router#conf t                                        
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#router ospf 1
Router(config-router)#network 192.168.0.1 0.0.0.255 area 0
Router(config-router)#network 10.0.0.1 255.0.0.0 area 0
Router(config-router)#exit
Router(config)#exit
`
Nota: para el comando "network" 

### Configuración del algoritmo IGRP
