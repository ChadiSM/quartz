
-----------------------

![[Pasted image 20251215211149.png]]

![[Pasted image 20251215213010.png]]
![[Pasted image 20251215213028.png]]

###### Encontramos otra vulnerabilidad leyendo los resultados de **wpscan** que es la siguiente 
![[Pasted image 20251216131230.png]]
https://github.com/hamkovic/Mail-Masta-Wordpress-Plugin-SQL-Injection-Vulnerability
![[Pasted image 20251216131254.png]]
###### Usamos esta ruta que contiene el parametro list_id que es vulnerable y utilizaremos la herramienta **slqmap** para extraer informacion de la maquina.
![[Pasted image 20251216131416.png]]
![[Pasted image 20251216131530.png]]
###### Acontinuacion vamos a usar la informacion obtenida para ganar mas, usaremos los parametros **-D nombreBaseDeDatos --tables** para que nos devuelva las tablas de la base de datos descrita
![[Pasted image 20251216132441.png]]
![[Pasted image 20251216132524.png]]

###### Continuamos con la misma logica, ahora que sabemos las tablas podemos ir a ver las columnas que la componen usando **-T nombreTabla --columns** 
![[Pasted image 20251216132858.png]]
![[Pasted image 20251216132918.png]]
###### Pero por ahora no vemos nada importante, podemos ver la password de elyana pero en formato hash por tanto no nos sirve.
###### Usabmos la vulnerabilidad donde teniamos un LFI para intentar ver el archivo **wp-config** donde suele haber credenciales. De la forma normal no vemos nada, por tanto, usamos el metodo **php://filter/convert.base64-encode/resource=** usando este metodo nos devuelve el contenido en base64, por tanto, copiamos dicho contenido dentro de un echo y hacemos un **base64 -d** para ver el contenido en texto claro.
![[Pasted image 20251216134104.png]]

###### Una vez hayamos iniciado sesion investigando hemos encontrado un apartado muy interesante llamado **Add Plugins**, intentamos subir un archivo cualquiera y acepta unicamente **.zip** . Osea que subimos una reverse shell en formato **.zip** y capturamos la peticion con burp y tras varias pruebas conseguimos lo siguiente ![[Pasted image 20251217114237.png]]
###### Cambiamos la extension, el content-type y conseguimos una shell al ir a la url donde se suben los archivos 
![[Pasted image 20251217114358.png]]
![[Pasted image 20251217114416.png]]
###### Haciendo una busqueda de archivos interesantes acabamos encontrando algo que nos da la contrasena de Elyana para poder conectarnos mediante ssh
![[Pasted image 20251217120003.png]]
![[Pasted image 20251217120157.png]]![[Pasted image 20251217120429.png]]
###### En la etapa de escalada de privilegios despues de probar con binarios o archvos leibles como el ejemplo anterior probamos con los privilegios **sudo** y encontramos oro
![[Pasted image 20251217121203.png]]
![[Pasted image 20251217121614.png]]
