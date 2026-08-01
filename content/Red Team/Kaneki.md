
----------

![[Pasted image 20260731161454.png]]

![[Pasted image 20260127110640.png]]

![[Pasted image 20260127110623.png]]
###### Del FTP extraemos los siguientes archivos
![[Pasted image 20260127110930.png]]
###### Hacemos un strings del binario **need_to_talk** y descubrimos la siguiente contrasena para sacar informacion de **.jpg**
![[Pasted image 20260127110831.png]]
![[Pasted image 20260127110857.png]]
![[Pasted image 20260127110909.png]]
![[Pasted image 20260127111009.png]]
###### Vamos a usar **cyberchief**, usamos de primeras **codigo morse** pasamos a **hex** y finalmente **base64** 
![[Pasted image 20260127111050.png]]
![[Pasted image 20260127111110.png]]
###### Volvemos a escanear sobre la nueva ruta 
![[Pasted image 20260127114220.png]]![[Pasted image 20260127114229.png]]

![[Pasted image 20260127121406.png]]

![[Pasted image 20260127121353.png]]
![[Pasted image 20260127121542.png]]
###### Encontramos un script a nombre de **root** que intentaremos explotar, el contenido es el siguiente
![[Pasted image 20260127124908.png]]
###### Buscamos por **escaping jails python o escapar celdas python** podemos encontrar material util como 
#jail
https://github.com/salvatore-abello/python-ctf-cheatsheet/blob/main/pyjails/README.md
https://anee.me/escaping-python-jails-849c65cf306e
https://book.hacktricks.wiki/en/generic-methodologies-and-resources/python/bypass-python-sandboxes/index.html?highlight=python%20sandbox#bypass-pickle-sandbox-with-the-default-installed-python-packages


![[Pasted image 20260127124817.png]]