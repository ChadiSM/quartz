
----------------

![[Pasted image 20260731155755.png]]
###### De primeras lo que encontramos en la maquina que vamos a trabajar es lo siguiente:
![[Pasted image 20251217125131.png]]
###### En el puerto 80 encontramos una web sin absolutamente nada mas que un titulo. Por lo que empezamos con la fase de investigacion
![[Pasted image 20251217124650.png]]
###### Despues de varias busquedas encontramos varias cositas, un apartado **scripts** donde parece almacenar codigo que veremos mas adelante, no obstante, en **reports** nos descarga un binario el cual si le hacemos un **strings** podemos ver informacion interesante
![[Pasted image 20251217124635.png]]
![[Pasted image 20251217125416.png]]
###### Aqui es donde parece haber la informacion mas importante. Nos vamos a crear un diccionario con los correos que hemos encontramos y vamo a probar fuerza bruta por si tuvieramos suerte.

dash
![[Pasted image 20251217133557.png]]
![[Pasted image 20251217135521.png]]

###### He estado un rato intentando fuerza bruta con los emails recopilados pero nada, buscando informacion he descubierto que es posible intentar registrarse con una cuenta ya existente y asi cambiarle la contrasena y vamos a intentarlo
![[Pasted image 20251217143734.png]]
###### Usando un null byte **%00** y en principio nos hemos registrado con el email **admin@bank.a**
![[Pasted image 20251217143856.png]]
###### Y efectivamente hemos conseguido logearnos como **admin@bank.a** 
###### En las funciones nuevas desbloqueadas capturando una de las peticiones encontramos una estructura xml por tanto podemo pensar en un **xxe attack** y vamos a intentarlo, primero capturamos la peticion 
![[Pasted image 20251223135630.png]]
![[Pasted image 20251223135644.png]]
###### Y efectivamente conseguimos el XXE y podemos leer archivos del sistema.
###### Vamos probando archivos de interes como por ejemplo **/etc/passwd
/etc/hosts
/etc/group
/var/www/html/config.php
/var/www/html/.env
/var/www/html/database.php
/var/www/html/settings.php
index.php
login.php
auth.php** ** 
###### Y encontramos informacion interesante en el archivo **acc.php**
![[Pasted image 20251223141533.png]]
###### Decodeamos el base64 y lo que nos devuelve son las credenciales del usuario **cyber**
**![[Pasted image 20251223141902.png]]**
###### Nos intentamos conectar a la aplicacion con las nuevas credenciales pero no podemos asi que probamos con ssh directamente a la maquina y voila
![[Pasted image 20251223142647.png]]
###### Tenemos privilegios sudo con un archivo muy llamativo que se encuentra en nuestro directorio
![[Pasted image 20251223173412.png]]
![[Pasted image 20251223173456.png]]
###### Vamos a borrar dicho script y vamo a crear uno nuestro 
![[Pasted image 20251223173552.png]]
****
###### Continuamos creando nuestro propio **run.py** en el que habra una rever shell a nuestra maquina 
![[Pasted image 20251223174744.png]]
**fijate como ahora tenemos todos los privilegios sobre el script.**
****
###### Si recordamos bien teniamos permisos **sudo en python3**  por tanto los usamos para correr el script que hemos creado.
![[Pasted image 20251223175711.png]]
![[Pasted image 20251223182404.png]]
###### En el directorio de **yash** encontramos un archivo llamado **fernet** con unas parecen credenciales encriptadas y buscando lo que es **fernet** efectivamente son y se pueden desencriptar con python3
![[Pasted image 20251223181200.png]]

###### Y con esa password podemos logearnos como **yash** mediante ssh
![[Pasted image 20251223181458.png]]