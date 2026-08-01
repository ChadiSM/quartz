
-----------------
![[Pasted image 20260731161310.png]]

![[Pasted image 20260216143229.png]]
###### Nos encontramos un wordpress, existe una seccion de comentarios donde nos aparece el mensaje de esperar moderacion, despues de intentar varias tecnicas **xss** sin existo, tiramos de **wpscan**. 
![[Pasted image 20260216143406.png]]
![[Pasted image 20260216143419.png]]
![[Pasted image 20260216143441.png]]
###### Ya tenemos por donde empezar a pensar en vectores, enumeramos posibles usuarios porque tenemos un **login** como siempre en wordpress
![[Pasted image 20260216143532.png]]
###### BOM! Encontramos un usuario, asi que intentamos un ataque de fuerza.
![[Pasted image 20260216143612.png]]
![[Pasted image 20260216143638.png]]
###### Una vez hemos conseguido entrar vamos a enumerar a ver que encontramos de interes, ademas, siempre tenemos la opcion e intentar mandarnos una reverse shell mediante los plugins.
![[Pasted image 20260216144351.png]]
###### Nos hemos llevado una sorpresa ya que hemos encontrado unas credenciales que intentaremos probar en ssh o quiza en el panel de worpress. Igualmente seguiremos investigando por si podriamos sacar mas informacion o lo comentado antes, una shell 
###### He probado las credenciales donde he podido sin mucha suerte, asi que optamos por el plan a que es el de editar un archivo de los plugins con una reverse shell y ganamos acceso al sistema
![[Pasted image 20260216145624.png]]
![[Pasted image 20260216145644.png]]
![[Pasted image 20260216150058.png]]
###### Ademas de las creenciales de la base de datos, se me ocurrio mirar los puertos internos, que quiza podamos encontrar algo ya que en el primer escaneo de la ip unicamente teniamos ssh y la web.
![[Pasted image 20260216150255.png]]
###### Tambien, intente conectarme a la base de datos desde el sistema pero no me fue posible por ser el usuario **www-data** pero desde la web **/phpmyadmin** si que puedo ver la base de datos
![[Pasted image 20260216150602.png]]
###### En la base de datos no encontre mucho, segui investigando por el sistema, volvi a los puertos internos y hay un login pero el cual aun tenemos credenciales ya que las probe todas y ninguna dio resultado, quiza sean para mas adelante. 
![[Pasted image 20260216155651.png]]
###### Seguimos investigando en el sistema por unas credenciales para el servicio en el 8080
###### Encontramos las credenciales del unico usuario del sistema **aubreanna**, asi que nos logeamos en el sistema y continuamos con la escalada
![[Pasted image 20260216155528.png]]
![[Pasted image 20260216155859.png]]
#ssh #sshportforwarding #sshport
###### Un rato despues de investigar a fondo el sistema, voy a tirar por los puertos internos ya que por credenciales creo haberlas encontrado todas, por tanto, haremos un **ssh portforwarding** que nos ayudara a ver esos servicios internos desde nuestro navegador lo cual para mi al menos me facilita mucho todo, la metodologia es la siguiente 
![[Pasted image 20260216164054.png]]
###### Escribimos el puerto local donde queremos escuchar la informacion que nos brindara el servicio alojado en **127.0.0.1:8080** y anadimos las credenciales ssh que poseemos.
###### La manera de comprobar que la conexion fue exitosa es 
![[Pasted image 20260216164233.png]]
###### Ahora si en nuestro navegador vamos a **http://localhost:9999** podremos ver 
![[Pasted image 20260216164305.png]]

###### Ahora lo que vamos a intentar es un ataque de fuerza sobre el formulario, buscando por internet he visto que las credenciales default son **admin** mas algo, por tanto, daremos un salto de fe a ver si funciona. Primero necesitamos saber cuales son los parametros a explotar 
![[Pasted image 20260217180239.png]]
###### Para este caso vamos a usar **zap** que es la opcion open source de burp suite, la idea es fuzzear la contrasena hasta comprobar quiza alguna respuesta distinta, empezaremos dandole a **quick start**, le damos a **Launch Browser** 
![[Pasted image 20260217192103.png]]
![[Pasted image 20260217192258.png]]
###### Como en burp, ponemos las credenciales y se nos guardara la peticion
![[Pasted image 20260217192331.png]]
###### Haremos clic derecho y buscaremos **fuzz**, le damos a **add** cuando tengamos marcado el campo que queremos fuzzear, una de las respuestas tiene menos bytes en la respuesta que el resto, asi que la probamos y tuvimos suerte
![[Pasted image 20260217192900.png]]
#jenkins
![[Pasted image 20260217192911.png]]
#groovy
###### Navegando por el software, encontre una zona donde poder lanzar scripst groovy, no tenia ni idea asi que despues de leer un rato, en hacktricks encontre lo siguiente 
![[Pasted image 20260217194506.png]]
![[Pasted image 20260217194551.png]]
![[Pasted image 20260217194452.png]]
![[Pasted image 20260217194605.png]]
###### Estamos en un contenedor, aunque hemos encontrado unas credenciales que nos ayudaran a salir de aqui 
![[Pasted image 20260217194831.png]]
###### Despues de un rato intentnado como poder escapar, he caido que quiza esa sea la contrasena del root de nuestro sistema princial, asi que la probe y bingo
![[Pasted image 20260217195015.png]]


