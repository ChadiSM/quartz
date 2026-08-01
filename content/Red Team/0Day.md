#nikto #enumeracion #cgi #ejecucioncomanos #comandos

------------
###### Empezamos como siempre enumerando puertos y directorios, encontramos puertos **22,80** y en los directorios encontramos cosas interesantes
![[Pasted image 20260123165804.png]]
![[Pasted image 20260123165823.png]]
![[Pasted image 20260123165833.png]]
###### No encontramos mucho mas pero por suerte leyendo descubrimos una herramienta nueva para enumerar vulnerabilidades web **nikto** la cual nos revela algo interesante
![[Pasted image 20260123170019.png]]
###### Buscamos mas informacion relacionada y encontramos un script
![[Pasted image 20260123170049.png]]
###### Gracias a este script ganamos una shell en la maquina victima, podemos lanzar comandos a nivel de sistema 
![[Pasted image 20260123170150.png]]
###### Despues de un rato de investigacion dentro de la maquina no encontramos nada que nos llame la atencion, por lo que volvemos a la clase **id_rsa** que encontramos al principio, lo que si hemos sacado es al usuario **ryan** por tanto, podemos suponer que esa clave le pertenece, asi que intentaremos logearnos como el 
![[Pasted image 20260123171018.png]]

###### No hemos tenido ninguna suerte con la clave y hemos desechado esa opcion, hemos buscado vulnerabilidades a nivel kernel y hemos encontrado cosas, antes de eso, hay un error que nos dio problemas y se soluciona asi 
#error #cc1 
![[Pasted image 20260123180405.png]]

![[Pasted image 20260123180535.png]]
![[Pasted image 20260123180549.png]]
#gcc #cc1 #errorgcc #errorcompilar
![[Pasted image 20260123181106.png]]
