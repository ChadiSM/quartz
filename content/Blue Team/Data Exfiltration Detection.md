
--------------
###### Filtramos por **query** porque queremos ver haciendo donde van nuestros datos 
![[Pasted image 20260415195531.png]]
###### Le aplicamos un filtro para que solo nos muestre las **query** que sean **>70**
![[Pasted image 20260415195656.png]]
###### Seguimos filtrando por el dominio al que va la fuga
![[Pasted image 20260415195903.png]]

###### Ahora vamos a seguir analizando pero desde **Splunk** vamos a usar la sintaxis de **Splunk** para ordeanr por **IP** de forma descente la cantidad de conexiones que ha habido
#splunk
![[Pasted image 20260415225556.png]]
###### Ahora que tenemos las **Ip's** con mas conexiones queremos saber los dominios que hemos visitado, volvemos al filtrado inicial para ver que queremos buscar y en este caso el campo por el que queremos filtrar es **query**
![[Pasted image 20260415230113.png]]
![[Pasted image 20260415230232.png]]
###### Analizando la imagen anterior podemos ver que existen consultas legitimas y otras que son las que debemos analizar y seguir el rastro porque es la fuga que estamos investigando.
###### Como sabemos que nos enfrentamos a un dominio largo podemos filtrar aun mas de la siguiente manera gracias a **where len(query)>30**
![[Pasted image 20260415230724.png]]
![[Pasted image 20260415230819.png]]![[Pasted image 20260415231210.png]]
![[Pasted image 20260415231224.png]]
###### Usamos **search query=""** porque conocemos el dominio y de esta forma quedarnos unicamente con el malicioso.
![[Pasted image 20260415231305.png]]
![[Pasted image 20260415231315.png]]

##### FTP Exfiltration
#exfiltrationFTP
**Isolate FTP control & data**
###### Para enfrentarnos a un exfiltration FTP debemos buscar credenciales en texto claro o subidas o descargas de archivos con los comandos **STOR**  para subidas y **RETR** para descargas
![[Pasted image 20260415231915.png]]
###### Con **ftp contains "STOR"** podemos ver las conexiones en las que se han visto subidas de archivos
![[Pasted image 20260415232039.png]]
###### A nosotros nos interesa filtrar tambien ya no solo por el metodo que se usa si no por la extension o tipo de archivo, vamos  probar a filtrar por **cvs**
![[Pasted image 20260415232249.png]]
###### Si le hacemos un **Follow -> tcp stream** al que involucra a **root** que es el critico podemos ver que ahi hay algo raro 
![[Pasted image 20260415232336.png]]
###### Tambien podemos filtrar por el tamano total del paquete ya que al fin y al cabo intentan sacar el maximo de datos posibles en el minimo de intentos necesarios 
![[Pasted image 20260415233022.png]]
![[Pasted image 20260415233221.png]]
![[Pasted image 20260415233050.png]]

![[Pasted image 20260415233305.png]]
![[Pasted image 20260415233313.png]]

![[Pasted image 20260415233448.png]]
![[Pasted image 20260415233501.png]]
![[Pasted image 20260415233621.png]]
###### Para este ejercicio me he ayudado de la pestana **Transmission Control Protocol** para averiguar el campo del peso del archivo, lo he incluido como columna en la tabla y voila
![[Pasted image 20260415233724.png]]

##### HTTP Exfiltration
#exfiltrationHTTP
###### Como en casos anteriores siempre buscaremos lo que salga de nuestros host hacia fuera si es que nos enfrentamos a una exfiltracion de datos por eso en el protocolo **HTTP** lo que debemos buscar es **POST**
![[Pasted image 20260415235256.png]]
###### En el siguiente ejemplo lo que vamos a hacer es filtrar por la media y el maximo de bytes enviados y a ordenarlos por el dominio
![[Pasted image 20260415235238.png]]
###### Hay un dominio que supera por casi el doble en bytes al resto asi que vamos a filtrar por ese 
![[Pasted image 20260415235542.png]]
###### Vamos a ir a **wireshark** a analizar mas a fondo 
![[Pasted image 20260415235711.png]]
###### Podemos ir mas alla con **Follow -> http stream** y ver el contenido de la conexion![[Pasted image 20260415235819.png]]
![[Pasted image 20260416000318.png]]
![[Pasted image 20260416000333.png]]
![[Pasted image 20260416000428.png]]
![[Pasted image 20260416000444.png]]

##### Data Exfiltration ICMP
#exfiltrationICMP
###### Filtramos con el comando **icmp.type = = 8** para ver los pings que salen de nuestros dispositivos a la red en caso de querer ver los que nos llaman seria con **0**. Podemos sospechar un paquete mas grande la media
![[Pasted image 20260416001108.png]]
###### Podemos filtrar usando **framel.len >100** para ver si hay mas como el sospechoso. Una forma de evidenciar aun mas la exfiltracion es que no existe una respuesta del otro lado por lo que es un sintoma mas.
![[Pasted image 20260416001214.png]]

