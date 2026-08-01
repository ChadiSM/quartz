
------------------------------

![[Pasted image 20260731160756.png]]

###### Empezamos haciendo fuzzing y encontramos virtual hosting, 

![[Pasted image 20251202100222.png]]

![[Pasted image 20251202100309.png]]

###### Usamos un **dirsearch -u** 


![[Pasted image 20251202100049.png]]

![[Pasted image 20251202100107.png]]

![[Pasted image 20251202100129.png]]

###### En la ruta **blog.vulnnet.thm** al hacer clic sobre un articulo del blog encontramos una ruta interesante a una api
![[Pasted image 20251202114635.png]]

![[Pasted image 20251202114700.png]]

###### Encontramos la ruta a una api que ademas es vulnerable a inyecciones sql. **Tenemos que tener en cuenta que he usado 0 or 1 =1 porque naturalmente la query estaba esperando recibir un numero no un string por eso no he empezado con las comillas de siempre**

###### Vamos a usar **Sqlmap** para esta parte de la maquina 

![[Pasted image 20251202120112.png]]


![[Pasted image 20251202114846.png]]
###### Descubrimos **blog y admin** como bases de datos. Vamos a enumerar dichas bases de datos
![[Pasted image 20251202115232.png]]
![[Pasted image 20251202115325.png]]

###### En este caso vamos a empezar por la tabla **be_users** 

![[Pasted image 20251202121617.png]]
![[Pasted image 20251202121631.png]]

###### E intentamos volcar lo que nos interesa que en este caso serian las tablas **username,password** 
****
![[Pasted image 20251202121841.png]]
![[Pasted image 20251202122106.png]]

****
###### Continuamos con la enumeracion en la otra base de datos que hemos encontrado llamada **blog** 
![[Pasted image 20251202123525.png]]
![[Pasted image 20251202123542.png]]
![[Pasted image 20251202123553.png]]
![[Pasted image 20251202123607.png]]
![[Pasted image 20251202123621.png]]
![[Pasted image 20251202123658.png]]
###### Esta parte es importante, lo que hacemos aqui es guardarnos **username y password** en archivos distintos para poder usar fuerza bruta, en este caso empezaremos por **password** ya que tenemos un posible **admin** de la otra base de datos que hemos bruteforceado. 

![[Pasted image 20251202123810.png]]
![[Pasted image 20251202124022.png]]
###### Donde **credentials.txt** es el archivo de texto con el hash que encontramos del usuario **chris** y **password.txt** es un archivo que contiene todas las **passwords** encontradas en la base de datos **blog**. Por tanto cuando haya un match este sera devuelto y podremos logearnos.

![[Pasted image 20251202124220.png]]

##### Navegamos por el software y encontramos un panel para subir archivos pero tiene la extension **.php** desactivada. Por tanto, podemos o bypasear la subida de archivos o **explorando por el software en ajustes hemos encontrado una opcion que desactiva la prohibicion de la extension** .php

![[Pasted image 20251202142150.png]]
![[Pasted image 20251202142221.png]]

###### Una vez hecha la subida de la reverse shell, nos dirijimos a la ruta donde esta almacenado nuestro script y estando en escucha en nuestro equipo conseguimos una reverse shell 

![[Pasted image 20251202142308.png]]

----------------------

#### En la fase de reconocimientos encontramos una carpeta oculta llamada **.mozilla** y lo que vamos a hacer es descargar dicho archivo buscando credenciales

###### Primero convertimos el archivo en formato **.zip**
![[Pasted image 20251202144821.png]]
**zip /directorioDondeQueremosElArchivo/nombreDelZip .nombreDelDirectorioAZipear -r**

![[Pasted image 20251202144932.png]]

###### Para poder descargar el archivo lo que hacemos es moverlo al servidor web para poder descargarlo desde el navegador.

![[Pasted image 20251202145152.png]]
![[Pasted image 20251202145126.png]]

![[Pasted image 20251202145251.png]]

![[Pasted image 20251202145651.png]]

###### Tenemos un archivo interesante que podria ser **profiles.ini**
![[Pasted image 20251202145811.png]]
![[Pasted image 20251202145853.png]]

**Nota que hemos cambiado el path del primer perfil por el path en el que hemos encontrado el archivo login.json** 
###### Haciendo uso de la herramienta **firefox_decrypt** vamos a intentar crackear lo que hemos descargado.
![[Pasted image 20251202150613.png]]

###### Al intentar logearnos desde ssh con las credenciales obtenidas no hemos conseguido ganar acceso al sistema, leyendo el archivo **/etc/passwd** nos damos cuenta que el usuario **chris_w** no tiene una cuenta o inicio de sesion en el sistema por tanto, vamos probando con los que si tienen acceso al sistema como usuario y la password obtenida hasta que conseguimos acceder:

![[Pasted image 20251202151055.png]]

![[Pasted image 20251202160044.png]]
###### Vemos que **openssl** posee capabilities por lo que vamos a intentar entrar por ahi.
![[Pasted image 20251202160331.png]]
![[Pasted image 20260123174936.png]]
###### Este es el script con el que vamos a escalar privilegios. Como en la maquina victima no disponemos de **gcc** lo creamos y compilamos en local y despues lo subimos a la maquina victima
![[Pasted image 20251202160641.png]]

###### Subimos el exploit a la maquina victima y **lo ejecutamos teniendo en cuenta la capabiliti antes encontrada que era opensssl, por tanto, necesitamos ejecutarlo usando esa ruta previamente**

![[Pasted image 20251202161047.png]]



# Fuentes

https://morgan-bin-bash.gitbook.io/linux-privilege-escalation/openssl-privilege-escalation













