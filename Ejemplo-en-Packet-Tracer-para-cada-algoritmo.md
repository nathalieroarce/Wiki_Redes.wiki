Para ejemplificar los diferentes algoritmos de enrutamiento se configuró una red sencilla compuesta por cuatro dispositivos finales, dos switches y dos routers, a continuación se especifican las configuraciones de cada uno: 

1. Dispositivos finales 
   * PC0: 
        IP Address: 192.168.1.2
        Subnet Mask: 255.255.255.0
        Default Gateway: 192.168.1.1
   * PC1:
        IP Address: 192.168.1.3
        Subnet Mask: 255.255.255.0
        Default Gateway: 192.168.1.1
   * PC2: 
        IP Address: 192.168.2.2
        Subnet Mask: 255.255.255.0
        Default Gateway: 192.168.2.1
   * PC3:
        IP Address: 192.168.2.3
        Subnet Mask: 255.255.255.0
        Default Gateway: 192.168.2.1

2. Switches
   * Switch0: 
         IP Address: 192.168.1.0
   * Switch1: 
         IP Address: 192.168.2.0

3. Routers
   * Router0: 
         * GigabitEthernet0/0: IP Address 192.168.1.1 y Subnet Mask 255.255.255.0
         * GigabitEthernet0/1: IP Address 10.12.1.0 y Subnet Mask 255.0.0.0
   * Router1: 
         * GigabitEthernet0/0: IP Address 10.12.1.0 y Subnet Mask 255.0.0.0 
         * GigabitEthernet0/1: IP Address 192.168.2.1 y Subnet Mask 255.255.255.0



