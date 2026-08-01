
-------------

![[Pasted image 20260605170521.png]]
###### Con la siguiente información comenzaremos por filtrar por la fecha y el usuario, al mencionarnos que existen archivos con una extensión rara podemos sospechar que todo empezó con una descarga así que empezaremos por el **event code 11** y también **event code 1** para ver dónde se generó y qué creó ademas del **event code 3** para identificar la IP de donde vino el malaware, vamos con la primera pregunta 

![[Pasted image 20260605170715.png]]
###### Mi metodologia ha sido empezar a filtrar por lo que conozco **.exe** ya que nos habla de un binario, **event code 11** por lo mencionado antes y a partir de ahi lo que he hecho es ir excluyendo las rutas que no me sirven y son legitimas con el siguiente filtro 
![[Pasted image 20260605170819.png]]
![[Pasted image 20260605170842.png]]




![[Pasted image 20260605173714.png]]
###### Filtramos por el **event code 1** para ver la creación del procesos relacionada al binario que queremos investigar y también por el propio nombre del binario 
![[Pasted image 20260605172740.png]]
![[Pasted image 20260605173520.png]]
###### Al filtrar por los procesos creados relacionados con el binario sospechoso me he encontrado esta cadena en **base64** la cual vamos a decodificar en **CyberChief**
![[Pasted image 20260605173619.png]]
###### Encontramos la prueba de que existe una técnica **beacon** que el atacante usa como **C2 Command** para ejecutar sus comandos

![[Pasted image 20260605174844.png]]
###### Vamos a filtrar por la vida del binario hasta intentar llegar al inicio o creación del proceso relacionado con el siguiente filtro 
![[Pasted image 20260605175017.png]]
![[Pasted image 20260605175106.png]]
![[Pasted image 20260605175126.png]]
###### Nos encontramos con este **log** donde **powershell** ejecuta la cadena **base64** que antes vimos era el inicio de la descarga del **binario** además del **beacon**. También podemos ver que **ParentImage** es **cmd.exe** por tanto ya podemos ver por donde tirar del hilo y ver qué inició **cmd** 

![[Pasted image 20260605175704.png]]
![[Pasted image 20260605175721.png]]
###### Igual que antes filtramos por lo que sabemos y necesitamos, **event code 1** para ver la creación de procesos relacionada el binario, al usar **sort time** iremos al final de la tabla para ver el primer log
![[Pasted image 20260605175844.png]]
###### **Powershell** abre **schtasks** para crear la tarea mostrada **CommandLine**


![[Pasted image 20260605180518.png]]
![[Pasted image 20260605180527.png]]
###### Al seguir tirando del mismo hilo usaremos el mismo filtro e investigaremos qué ocurrió
![[Pasted image 20260605180629.png]]

###### La primera vez que cambia el usuario de **Keegan** a **NT AuthoritySystem** es este log, por tanto, iremos un log más al pasado
![[Pasted image 20260605180741.png]]


![[Pasted image 20260605181325.png]]
![[Pasted image 20260605181312.png]]
###### Mantenemos el mismo filtro aunque esta vez lo que nos interesa es la informacion **dns**  por tanto lo que queremos es **event code 22**
![[Pasted image 20260605181419.png]]



![[Pasted image 20260605182530.png]]
###### Primero filtramos por lo que sabemos y lo que necesitamos que en este caso es **event code 11** que es el momento en el que se crea el binario en nuestro sistema, es decir, la primera vez que el binario toca nuestro disco duro
![[Pasted image 20260605182637.png]]
###### Ahora ya sabemos la carpeta que tenemos que investigar **C:\Windows\Temp**


![[Pasted image 20260605184026.png]]
###### Cuando hablamos de descargas debemos buscar el **event code 11** y ya sabemos de la captura anterior que la ruta es **C:\Windows\Temp** y al hablarnos de **powershell script** sabemos que la extensión será **.ps1** 
![[Pasted image 20260605184219.png]]

![[Pasted image 20260605184808.png]]
###### En este caso sabemos el nombre del **script** y queremos saber el **hash** por lo que nos ayudaremos de los **event code 15 y 23**. **15** Está relacionado a **FileCreateStreamHash** que se genera cuando se descarga un archivo de internet. **23** Está relacionado a **File Delete** que **sysmon** suele guardar el hash de un archivo justo en el momento que alguine o el propio **malware** lo borra.
![[Pasted image 20260605185101.png]]

![[Pasted image 20260605185255.png]]
###### No sabía como buscar **ransomware note** o qué formas tienen los atacantes así que primero tiré de google
![[Pasted image 20260605185343.png]]
###### Ahora con una pista de la que tirar vamos a intentar filtrar e investigar 
![[Pasted image 20260605185423.png]]

