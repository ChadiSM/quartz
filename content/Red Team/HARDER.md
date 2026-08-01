
-----------------

![[Pasted image 20260731161208.png]]
###### Principalmente tenemos un puerto 80 y ddos puertos ssh, la web que tenemos es 
![[Pasted image 20260212160550.png]]
###### No parece haber mucho, ni con gobuster ni con wfuzz he conseguido saar mucho, capturando la peticion de la web principal se filtra un dominio asi que vamos a seguir por ahi 
![[Pasted image 20260212160652.png]]
![[Pasted image 20260212160708.png]]
###### **Como** no vemos mucho mas, intentaremos fuzzear por subominios
![[Pasted image 20260212160746.png]]
![[Pasted image 20260212160936.png]]
###### Como hasta ahora no he conseguido avanzar volvemos sobre nuestros pasos, en el fuzzing vi una ruta rara **/.git** pero queria investigar mas, buscamos por internet y encontramos una herramienta para dumpear repostorios de github expuestos
**Tener en cuenta que hemos creado un (env)de python para mayor manejabilidad**
![[Pasted image 20260212231215.png]]
![[Pasted image 20260212231153.png]]
###### Y aqui tenemos toda la informacion sobre el repositorio, nos lo vuelca en la carpeta DIR
![[Pasted image 20260212234035.png]]
![[Pasted image 20260212234203.png]]
**el codigo alfanumerico son los comits y el id por tanto**
###### Usamos **git checkout .** para actualizar toda la informacion y previos commits, encontramos algo en el archivo **.gitignore**
![[Pasted image 20260213000043.png]]
![[Pasted image 20260213000121.png]]
###### Navegando por los distintos archivos de codigo hay unos interesantes 
![[Pasted image 20260213003209.png]]
###### Vemos que requiere tanto **credentials.php** que no esta en nuestro poder pero **hmac.php** si
![[Pasted image 20260213003302.png]]
###### Buscando **bypass hmac** encontre un articulo 
![[Pasted image 20260213003346.png]]
###### Podemos vulnerar creando una falla logica en el script en el que el valor **$secret** es **false** por lo que ya no necesitamos la variable y el script puede seguir corriendo
![[Pasted image 20260213003519.png]]
###### La parte clave aqui es que en nuestro caso **nonce** es **n**, **hostname** es **host** y **hmac** es **h** por que una vez adaptada la url, lo que debemos hacer previamente es
![[Pasted image 20260213003153.png]]
![[Pasted image 20260213003705.png]]
###### Vamos a la url, nos logeamos y vemos lo siguiente 
![[Pasted image 20260213005228.png]]
###### Podemos capturas la peticion y redirigirla hacia la direccion IP que nos indica
![[Pasted image 20260213005345.png]]
###### Me ha dado muchisimos problemas y decidi crear una excepcion que remplace directamente e incluya el **x-forwarde-for** de esta forma y me funciono 
![[Pasted image 20260213123404.png]]
![[Pasted image 20260213123428.png]]
###### Ahora al capturar la peticion directamente nos anade la redireccion
![[Pasted image 20260213123454.png]]
###### Enviarnos una shell no me ha funcionado por ninguna de las maneras asi que vamos enumerando a mano, he buscado suids, id_rsa, crontab pero solo me ha funcionado y aparecido algo curioso cuando he buscado por la extension **.sh**
![[Pasted image 20260213131541.png]]![[Pasted image 20260213131558.png]]