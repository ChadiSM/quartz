#suidfind #find #sar2html #sar2htm 

------------

![[Pasted image 20260731155902.png]]

![[Pasted image 20260126160007.png]]
![[Pasted image 20260126155931.png]]
![[Pasted image 20260126161812.png]]
![[Pasted image 20260126163443.png]]
###### Navegando por todas los directorios que hemos encontrado, encontramos algo interesante y es **sar2html**, buscamos algo de informacion a ver si hay vulnerabilidades o scripts y encontramos lo siguiente 
![[Pasted image 20260126173207.png]]
###### Comprobamos la prueba de concepto http://ip-10-64-151-201.ec2.internal.thm/joomla/_test/index.php?plot=;whoami y nos devuelve algo interesante como dice la documentacion
![[Pasted image 20260126173413.png]]
###### Analizamos el actual directorio y encontramos algo de interes
![[Pasted image 20260126174857.png]]
![[Pasted image 20260126174924.png]]
###### Pasamos a intentar enumerar usuarios para un ataque de fuerza 
![[Pasted image 20260126173752.png]]
###### Nos conectamos por ssh a **basterd** ya que disponemos de sus credenciales
![[Pasted image 20260126180825.png]]

![[Pasted image 20260126180812.png]]

###### Encontramos la contrasena del otro usuario del sistema, nos logeamos como stoner y enumeramos en ambos equipos vulnerabilidades, en la cuenta de **basterd** permisos para correr **find** como **suid** 
![[Pasted image 20260126180948.png]]
