
-----------
#### Escenario: 
- ###### Investigacion compromiso de acceso inicial mediante documentos maliciosos.
#### Herramientas:
- ###### Windows event logs, Sysmon.

#### Risk of Exposed RDP
#RDPexposed

###### Filtramos por el **id 4625** para ver los logins fallidos
![[Pasted image 20260421002108.png]]

###### A nosotros nos interesan varios datos de cada evento, el usuario que fallo el inicio de sesion, el **logon type** de tipo **3** o **10** que nos dice que fue una conexion por **RDP**
![[Pasted image 20260421003859.png]]
###### Nos aparecen un total de **1559** eventos por lo que es normal sospechar que quiza consiguieron ganar acceso asi que esta filtramos por el **id 4624** para ver los inicios exitosos de sesion
![[Pasted image 20260421004122.png]]
![[Pasted image 20260421004458.png]]
###### A la misma hora exacta encontramos dos inicios de sesion sospechosos por el tipo de logon **3** nos indica **RDP** y la **IP** externa **203[.]205[.]107/118[.]69[.3]2[.]92**. Unos segundos mas tarde encontramos un inicio de sesion de la misma **IP 203*** 
![[Pasted image 20260421004718.png]]
###### Ahora investigaremos que hizo exactamente el usuario gracias al **logon ID**. Navegamos por el panel a la izquierda como marcamos en la siguiente captura
![[Pasted image 20260421005055.png]]
![[Pasted image 20260421005121.png]]


![[Pasted image 20260421010937.png]]

![[Pasted image 20260421010710.png]]


![[Pasted image 20260421011143.png]]
###### Filtramos por el **id 4624** para los inicios de sesion exitosos y buscamos en el campo **logon type: 10** para conexiones **RDP** 
![[Pasted image 20260421011234.png]]

![[Pasted image 20260421011527.png]]
###### Para responder a esta pregunta necesitamos un poco de teoria, al producirse una intrusion por **RDP** nos encontraremos dos eventos:
- ###### **Logon type: 3**: Es la primera presentacion a nivel red de la maquina atacante y nosotros por lo que es donde podremos encontrar el **hostname** real de la maquina.
- ###### **Logon type: 10**: Se genera un instante despues cuando se crea la sesion grafica, en este momento el atacante ya esta en nuestro sistema.
![[Pasted image 20260421012029.png]]

------------------

#### Initial Access Phising
#phisingInitialAccess

##### Binary Attachments:
- ###### En muchos casos nos vamos a encontrar que los atacantes intentan confundir al usuario usando dobles extensiones tal que **.pdf.exe** como windows esconde las extensiones conocidas por defecto el usuario unicamente veria **.pdf** 
- ###### Nosotros en el **log sysmon** veremos un **event id 1** y la ruta completa **/users/user/downloads/archivomalicioso.pdf.exe** 
- ###### Otra forma es intentar confundir con nombres muy parecidos a la pagina oficial **tryhatme.com**
![[Pasted image 20260421012937.png]]
##### LNK Attachments:
- ###### En este caso se abusca usar **link shortcuts** para acortar una url claramente maliciosa y hacerl parecer legitima. 
- ###### Nosotros como **SOC** veremos que un **googlechrome.exe** ha abierto **powershell.exe** 

![[Pasted image 20260421013518.png]]
###### Nos dan una direccion url maliciosa que abre una terminal que ejecuta comandos y nos da la respuesta pero vamos a investigar un poco el archivo con la opcion **propiedades** a ver si pudieramos averiguar mas 
![[Pasted image 20260421013629.png]]
###### Ahi podemos ver que el **name** es una **url** pero el **tipo** es de un **binario** lo que nos haria sospechar que de hacer doble clic seguramente nos infectara el equipo.

![[Pasted image 20260421014217.png]]
###### Extraemos **.zip** que nos dan y tenemos dos archivos un **png** y un **shortcut** simulando una **url** legitima. Vamos a usar el boton **propiedades** para poder ver la **url** completa
![[Pasted image 20260421014328.png]]

![[Pasted image 20260421014501.png]]
###### Tenemos un archivo **.evtx** para investigar logs en **event viewer** y para buscar la respuesta nos centraremos en **event ID 22** que son las consultas **DNS** en ella encontramos la respuesta
![[Pasted image 20260421014611.png]]

---------

![[Pasted image 20260421015619.png]]
###### Buscamos por el **id 11** que es el que corresponde a la descarga y creacion de un archivo en nuestro equipo
![[Pasted image 20260421015733.png]]

###### Buscamos de nuevo otro **id 11** relacionado con el evento anterior, al ser un **.zip** en algun momento y se descomprimira ese archivo
![[Pasted image 20260421015912.png]]

![[Pasted image 20260421020128.png]]
###### En el caso de el usuario finalmente haga clic sobre el **.exe** resultante del **.zip** malicioso se creara una **event 1** que es el que nos indica que un nuevo proceso se ha creado. Nuestro trabajo es seguir relacionando y buscar ayudandonos del **current directory**, **ParentImage** para saber con exactitud el proceso malicioso.
![[Pasted image 20260421020439.png]]

![[Pasted image 20260421020702.png]]
###### En cuanto nos hablan de **dominios dns** nuestro cerebro debe pensar directamente en **event 22** para ver las conexiones
![[Pasted image 20260421020737.png]]

#### Initial Access USB
#usbinitialaccess
![[Pasted image 20260421021259.png]]
###### Queremos ver los archivos creados asi que buscamos **event id 11**
![[Pasted image 20260421021329.png]]

![[Pasted image 20260421021414.png]]
###### Queremos ver que se ha volvado en nuestro sistema asi que buscamos por **id event 13**
![[Pasted image 20260421021532.png]]

![[Pasted image 20260421021725.png]]
###### Si queremos ver donde mas se infecto el equipo miraremos el **event id 11** que hace referencia a la creacion de archivos.
![[Pasted image 20260421021805.png]]

