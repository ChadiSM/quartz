
--------------

![[Pasted image 20260731161813.png]]
###### Empezamos la maquina logeandonos via ssh con unas credenciales que nos deja el ejercicio
![[Pasted image 20260112171544.png]]
###### Una vez dentro del sistema subimos **linpeas** y podemos ver que existe una **cron** la cual le hace una peticion a un dominio y ejecuta el codigo del archivo en bash. Nos vamos a aprovechar de esto editando el **/etc/hosts** para que apunte a nuestra maquina
![[Pasted image 20260112171702.png]]
###### Es importnate fijarnos en la url que pide el **cron**, hemos tenido que crear esa jerarquia de carpetas en nuestra maquina para poder bypasear la logica y que asi nos devuelva nuestra shell como **bob**
###### Dentro del sistema como **bob** unicamente encontramos de interes la tercera parte de la contrasena de **chad**, subimos linpeas, enumeramos todo lo que podemos pero no hay mayor diferencia que con **notsus** . Por tanto vamos a intentar enumerar usuarios usando el **/login.php** que antes hemos encontrado
![[Pasted image 20260112175501.png]]
###### Iteramos sobre el usuario usando el mensaje de error que nos lanza el login para descartar los usuarios que no existen y cuando cambie el mensaje de error nos devuelve a **puppet** . Ahora vamos con la contrasena, nos fijamos que el mensaje de error cambia, ahora es **Bad password** por lo que con el mismo script que usamos para el usuario ahora vamos con la contrasena
![[Pasted image 20260112175627.png]]
###### Conseguimos logearnos de manera satisfactoria.
![[Pasted image 20260112175651.png]]

![[Pasted image 20260112212031.png]]
###### Nos logeamos como **molly-milk** y podemos leer la siguiente flag.
###### Para conseguir la siguiente flag vamos a volver al apartado donde podiamos pedir facts y con la cual podiamos interactuar de manera que quiza podamos sacar algo de informacion 
![[Pasted image 20260112212223.png]]
###### Fuzzeamo el numero que contiene **fact** y jugamos con fuzz para ocultar lo que abunda e ir filtrando infomacion hasta obtener 
![[Pasted image 20260112212405.png]]
###### Usamos burp suite para ver la respuesta en funcion del **id** pero no vemos nada aunque si nos devuelve mensajes que nos hace pensar que estamos en el buen camino. 
###### Ahora vamos a fuzzear por el usuario, ya habiamos descubierto que es **guest** en **base32** por lo que vamo a pasar **molly-milk** a **base32** y usaremos la misma tecnica pero cambiando el usuario.
![[Pasted image 20260112212651.png]]
![[Pasted image 20260112212802.png]]
###### Tenemos las 3 partes que componen el total de la contrasena de **chad-cherry** y nos logeamos. Encontramos un **.wav** y leyendo existe un repositorio con un script que convierte el audio en imagen. Vamo a probar, usamos **xdg-open nombreArchivo** para abrir la imagen **.png**
![[Pasted image 20260112214613.png]]

![[Pasted image 20260112214804.png]]
![[Pasted image 20260112214953.png]]

