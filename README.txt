TP Evaluativo - Git y Gestión de Red en Windows
Alumno

Nombre: Agustín Álvarez Cignoni

Ítem 1 - Configuración IP Estática
Enunciado resumido

Configurar una dirección IP estática dentro del mismo rango de red, utilizar DNS distintos a Google y verificar la conectividad mediante ping.

Salida de ipconfig /all
Configuraci¢n IP de Windows

   Nombre de host. . . . . . . . . : DESKTOP-M2ALE6B
   Sufijo DNS principal  . . . . . : 
   Tipo de nodo. . . . . . . . . . : h¡brido
   Enrutamiento IP habilitado. . . : no
   Proxy WINS habilitado . . . . . : no

Adaptador de Ethernet Ethernet:

   Sufijo DNS espec¡fico para la conexi¢n. . : 
   Descripci¢n . . . . . . . . . . . . . . . : Realtek PCIe GbE Family Controller
   Direcci¢n f¡sica. . . . . . . . . . . . . : F4-B5-20-38-69-32
   DHCP habilitado . . . . . . . . . . . . . : no
   Configuraci¢n autom tica habilitada . . . : s¡
   V¡nculo: direcci¢n IPv6 local. . . : fe80::39b6:40b3:7b6e:8c4c%5(Preferido) 
   Direcci¢n IPv4. . . . . . . . . . . . . . : 10.101.101.142(Preferido) 
   M scara de subred . . . . . . . . . . . . : 255.255.255.0
   Puerta de enlace predeterminada . . . . . : 10.101.101.1
   IAID DHCPv6 . . . . . . . . . . . . . . . : 116700448
   DUID de cliente DHCPv6. . . . . . . . . . : 00-01-00-01-29-96-B9-0D-F4-B5-20-38-69-32
   Servidores DNS. . . . . . . . . . . . . . : 1.1.1.1
                                       1.0.0.3
   NetBIOS sobre TCP/IP. . . . . . . . . . . : habilitado

Adaptador de Ethernet VirtualBox Host-Only Network:

   Sufijo DNS espec¡fico para la conexi¢n. . : 
   Descripci¢n . . . . . . . . . . . . . . . : VirtualBox Host-Only Ethernet Adapter
   Direcci¢n f¡sica. . . . . . . . . . . . . : 0A-00-27-00-00-09
   DHCP habilitado . . . . . . . . . . . . . : no
   Configuraci¢n autom tica habilitada . . . : s¡
   V¡nculo: direcci¢n IPv6 local. . . : fe80::166f:6ed0:db09:2c37%9(Preferido) 
   Direcci¢n IPv4. . . . . . . . . . . . . . : 192.168.56.1(Preferido) 
   M scara de subred . . . . . . . . . . . . : 255.255.255.0
   Puerta de enlace predeterminada . . . . . : 
   IAID DHCPv6 . . . . . . . . . . . . . . . : 168427559
   DUID de cliente DHCPv6. . . . . . . . . . : 00-01-00-01-29-96-B9-0D-F4-B5-20-38-69-32
   Servidores DNS. . . . . . . . . . . . . . : fec0:0:0:ffff::1%1
                                       fec0:0:0:ffff::2%1
                                       fec0:0:0:ffff::3%1
   NetBIOS sobre TCP/IP. . . . . . . . . . . : habilitado

Salida de ping

Haciendo ping a clarin.com [104.18.6.141] con 32 bytes de datos:
Respuesta desde 104.18.6.141: bytes=32 tiempo=4ms TTL=57
Respuesta desde 104.18.6.141: bytes=32 tiempo=4ms TTL=57
Respuesta desde 104.18.6.141: bytes=32 tiempo=3ms TTL=57
Respuesta desde 104.18.6.141: bytes=32 tiempo=3ms TTL=57

Estad¡sticas de ping para 104.18.6.141:
    Paquetes: enviados = 4, recibidos = 4, perdidos = 0
    (0% perdidos),
Tiempos aproximados de ida y vuelta en milisegundos:
    M¡nimo = 3ms, M ximo = 4ms, Media = 3ms

Capturas
Configuración IP
![Ping](capturas/item1_ip_final.png)

Ping exitoso
![Ping](capturas/item1_ping.png)

Respuestas
¿Qué criterio usaste para elegir tu IP estática?

Elegí una IP dentro del mismo rango de la red local. Mi red utiliza el rango 192.168.1.x, por lo que configuré una dirección libre dentro de ese rango. Verifiqué que no coincidiera con la puerta de enlace ni con otros dispositivos para evitar conflictos de IP.

¿Por qué el enunciado prohíbe usar los DNS de Google?

Algunas organizaciones restringen el uso de DNS externos por cuestiones de seguridad, auditoría o filtrado de contenido. Además, utilizar DNS distintos permite comprobar que la resolución de nombres funciona correctamente con otros proveedores.

-------------------------------------------------------

Ítem 2 - Trazado de Ruta y Conexiones Activas
Enunciado resumido

Analizar la ruta hacia clarin.com y observar las conexiones TCP activas en el puerto 443.

Salida de tracert

Traza a la direcci¢n clarin.com [104.18.7.141]
sobre un m ximo de 30 saltos:

  1    <1 ms    <1 ms    <1 ms  10.101.101.1 
  2     1 ms     1 ms     *     192.168.1.1 
  3     4 ms     3 ms     3 ms  200.51.241.1 
  4     3 ms     3 ms     3 ms  213.140.39.117 
  5     2 ms     1 ms     2 ms  213.140.39.116 
  6     5 ms     4 ms     4 ms  cloudflare-ae70-0-grtbueba1.net.telefonicaglobalsolutions.com [94.142.103.101] 
  7    14 ms     8 ms     8 ms  198.41.228.7 
  8     3 ms     3 ms     3 ms  104.18.7.141 

Traza completa.


Salida de netstat
  TCP    10.101.101.142:60176   172.172.255.218:443    ESTABLISHED
  TCP    10.101.101.142:60177   172.172.255.218:443    ESTABLISHED
  TCP    10.101.101.142:60181   140.82.112.26:443      ESTABLISHED
  TCP    10.101.101.142:60182   104.18.39.21:443       ESTABLISHED
  TCP    10.101.101.142:60211   35.201.119.151:443     ESTABLISHED
  TCP    10.101.101.142:60290   34.76.0.142:443        ESTABLISHED
  TCP    10.101.101.142:60351   104.18.32.47:443       CLOSE_WAIT
  TCP    10.101.101.142:60384   23.64.58.140:443       ESTABLISHED
  TCP    10.101.101.142:60385   13.107.3.254:443       TIME_WAIT
  TCP    10.101.101.142:60386   52.108.9.254:443       TIME_WAIT
  TCP    10.101.101.142:60387   85.210.247.132:443     TIME_WAIT
  TCP    10.101.101.142:60388   204.79.197.222:443     TIME_WAIT
  TCP    10.101.101.142:60397   13.107.253.33:443      ESTABLISHED
  TCP    10.101.101.142:60398   150.171.73.254:443     ESTABLISHED
  TCP    10.101.101.142:60399   150.171.85.254:443     ESTABLISHED
  TCP    10.101.101.142:60400   204.79.197.222:443     ESTABLISHED
  TCP    10.101.101.142:60404   150.171.64.254:443     ESTABLISHED
  TCP    10.101.101.142:60405   13.107.6.254:443       ESTABLISHED
  TCP    10.101.101.142:60406   4.150.240.10:443       ESTABLISHED

Capturas

![Ping](capturas/item2_netstat.png)

![Ping](capturas/item2_tracert.png)

Respuestas

El mayor aumento de latencia se observa entre los saltos 5 y 6, donde el tiempo pasa aproximadamente de 2 ms a 15 ms, con un incremento de 13 ms. Esto podría indicar el paso desde la red local o metropolitana del proveedor hacia una red troncal (backbone) de mayor alcance, posiblemente un enlace de larga distancia o un punto de intercambio de tráfico entre operadores. El nombre del host del salto 6 muestra referencias a Telefónica Global Solutions, lo que sugiere que en ese punto el tráfico ingresa a una red de transporte internacional o de gran escala.

Conexiones al puerto 443

Sí, existen conexiones establecidas al puerto 443. Por ejemplo:
•	IP remota: 172.172.255.218:443 – Estado: ESTABLISHED 
•	IP remota: 104.18.39.21:443 – Estado: ESTABLISHED 
•	IP remota: 140.82.113.25:443 – Estado: ESTABLISHED 
El estado ESTABLISHED indica que la conexión TCP se encuentra activa y que se están intercambiando datos entre el equipo local y el servidor remoto. El puerto 443 se utiliza para tráfico HTTPS, es decir, navegación web segura, aplicaciones en línea, servicios en la nube y actualizaciones de software.
En esta línea:
TCP 10.101.101.142:60415 140.82.113.25:443 ESTABLISHED
•	10.101.101.142:60415 → Tu computadora. 
•	140.82.113.25:443 → Servidor remoto. 
•	ESTABLISHED → La conexión está abierta y funcionando. 
Los otros estados que aparecen son:
•	ESTABLISHED → conexión activa. 
•	TIME_WAIT → la conexión terminó recientemente y Windows está esperando para cerrarla completamente. 
•	CLOSE_WAIT → el servidor cerró la conexión y tu equipo está terminando el proceso de cierre. 


Ítem 3 - Consultas DNS y Registros MX
Enunciado resumido

Consultar registros DNS de clarin.com utilizando el DNS configurado y un DNS externo.

nslookup clarin.com
Servidor:  one.one.one.one
Address:  1.1.1.1

Respuesta no autoritativa:
Nombre:  clarin.com
Addresses:  2606:4700::6812:68d
          2606:4700::6812:78d
          104.18.7.141
          104.18.6.141

nslookup -type=MX clarin.com
Servidor:  one.one.one.one
Address:  1.1.1.1

Respuesta no autoritativa:
clarin.com      MX preference = 0, mail exchanger = clarin-com.mail.protection.outlook.com
nslookup google.com 1.1.1.1
Servidor:  one.one.one.one
Address:  1.1.1.1

Respuesta no autoritativa:
Nombre:  google.com
Addresses:  2800:3f0:4002:815::200e
          142.251.129.110
Captura

![Ping](capturas/item3_nslookup.png)


Respuestas
¿Qué dirección IP devuelve clarin.com?

El dominio devolvió las direcciones IPv4 104.18.7.141 y 104.18.6.141.

¿Cuántos servidores MX aparecen?

Aparece un único servidor MX:

clarin-com.mail.protection.outlook.com

Prioridad: 0.

¿Coincide el DNS configurado?

Sí. El DNS mostrado es 1.1.1.1 (Cloudflare), coincidiendo con la configuración estática.

Tener dos DNS proporciona redundancia en caso de falla del servidor principal.
























Configuraci¢n IP de Windows

   Nombre de host. . . . . . . . . : DESKTOP-M2ALE6B
   Sufijo DNS principal  . . . . . : 
   Tipo de nodo. . . . . . . . . . : h¡brido
   Enrutamiento IP habilitado. . . : no
   Proxy WINS habilitado . . . . . : no

Adaptador de Ethernet Ethernet:

   Sufijo DNS espec¡fico para la conexi¢n. . : 
   Descripci¢n . . . . . . . . . . . . . . . : Realtek PCIe GbE Family Controller
   Direcci¢n f¡sica. . . . . . . . . . . . . : F4-B5-20-38-69-32
   DHCP habilitado . . . . . . . . . . . . . : s¡
   Configuraci¢n autom tica habilitada . . . : s¡
   V¡nculo: direcci¢n IPv6 local. . . : fe80::39b6:40b3:7b6e:8c4c%5(Preferido) 
   Direcci¢n IPv4. . . . . . . . . . . . . . : 10.101.101.12(Preferido) 
   M scara de subred . . . . . . . . . . . . : 255.255.255.0
   Concesi¢n obtenida. . . . . . . . . . . . : mi‚rcoles, 3 de junio de 2026 14:22:11
   La concesi¢n expira . . . . . . . . . . . : mi‚rcoles, 3 de junio de 2026 15:07:10
   Puerta de enlace predeterminada . . . . . : 10.101.101.1
   Servidor DHCP . . . . . . . . . . . . . . : 10.101.101.1
   IAID DHCPv6 . . . . . . . . . . . . . . . : 116700448
   DUID de cliente DHCPv6. . . . . . . . . . : 00-01-00-01-29-96-B9-0D-F4-B5-20-38-69-32
   Servidores DNS. . . . . . . . . . . . . . : 1.1.1.3
                                       1.0.0.3
   NetBIOS sobre TCP/IP. . . . . . . . . . . : habilitado

Adaptador de Ethernet VirtualBox Host-Only Network:

   Sufijo DNS espec¡fico para la conexi¢n. . : 
   Descripci¢n . . . . . . . . . . . . . . . : VirtualBox Host-Only Ethernet Adapter
   Direcci¢n f¡sica. . . . . . . . . . . . . : 0A-00-27-00-00-09
   DHCP habilitado . . . . . . . . . . . . . : no
   Configuraci¢n autom tica habilitada . . . : s¡
   V¡nculo: direcci¢n IPv6 local. . . : fe80::166f:6ed0:db09:2c37%9(Preferido) 
   Direcci¢n IPv4. . . . . . . . . . . . . . : 192.168.56.1(Preferido) 
   M scara de subred . . . . . . . . . . . . : 255.255.255.0
   Puerta de enlace predeterminada . . . . . : 
   IAID DHCPv6 . . . . . . . . . . . . . . . : 168427559
   DUID de cliente DHCPv6. . . . . . . . . . : 00-01-00-01-29-96-B9-0D-F4-B5-20-38-69-32
   Servidores DNS. . . . . . . . . . . . . . : fec0:0:0:ffff::1%1
                                       fec0:0:0:ffff::2%1
                                       fec0:0:0:ffff::3%1
   NetBIOS sobre TCP/IP. . . . . . . . . . . : habilitado

-----------------------------------------------------------------------------------------------

Haciendo ping a clarin.com [104.18.6.141] con 32 bytes de datos:
Respuesta desde 104.18.6.141: bytes=32 tiempo=11ms TTL=57
Respuesta desde 104.18.6.141: bytes=32 tiempo=3ms TTL=57
Respuesta desde 104.18.6.141: bytes=32 tiempo=3ms TTL=57
Respuesta desde 104.18.6.141: bytes=32 tiempo=3ms TTL=57

Estadísticas de ping para 104.18.6.141:
    Paquetes: enviados = 4, recibidos = 4, perdidos = 0
    (0% perdidos),
Tiempos aproximados de ida y vuelta en milisegundos:
    Mínimo = 3ms, Máximo = 11ms, Media = 5ms

-----------------------------------------------------------------------------------------------