
------------
![[Pasted image 20260408161359.png]]
###### En mi caso para no volvereme loco, he buscado primero en un paquete cualquiera el dato de la fecha y posteriormente incluido en la tabla como filtro, luego he buscado por **http** y organizado por fechas de manera que la ultima es la primera peticion
![[Pasted image 20260408161704.png]]

![[Pasted image 20260408161950.png]]
###### Usando **control + F** podemos filtrar por strings, buscando por la extension que nos pide **.zip** encontramos el nombre 
![[Pasted image 20260408162125.png]]

![[Pasted image 20260408162149.png]]
###### El dominio que aloja el malicious zip lo podemos encontrar en la pestana **hypertext transfer protocol**
![[Pasted image 20260408162254.png]]

![[Pasted image 20260408162313.png]]
###### Este paso podemos lograrlo de la siguiente manera, usando sobre el paquete en cuestion la opcion **Follow -> HTTP stream** para poder recomponer todos los paquetes sueltos y ver la conversacion completa. Nos interesan las primeras lineas que es donde podremos ver el nombre el archivo del contenido.
![[Pasted image 20260408162500.png]]

![[Pasted image 20260408162523.png]]
###### Al igual que en la anterior desde la misma ventana de **http stream** podemos ver el nombre del server entre las cabeceras 
![[Pasted image 20260408163115.png]]

![[Pasted image 20260408163029.png]]
###### Desde ls misma ventana un poco mas arriba podremos ver la version del servidor
![[Pasted image 20260408163205.png]]

![[Pasted image 20260408173843.png]]
###### Para este ejercicio hemos tenido que tocar los ajustes para poder ver el nombre el dns de la siguiente forma 
![[Pasted image 20260408173935.png]]
###### Marcando la opcion seleccionada estara todo configurado de forma correcta.
![[Pasted image 20260408173954.png]]
###### En los hint de tryhackme nos dicen en que baremos de tiempo debemos mirar asi que aplicamos un filtro usano **frame.time**
![[Pasted image 20260408174118.png]]
###### Para hacerme la vida mas facil lo que he hecho ha sido hacer clic sobre la pestana **source** de manera que se organiza toda la informacion
------------------------
![[Pasted image 20260408175217.png]]
###### Con el filtro anterior del tiempo anadimos una busqueda por string usando **contro + F** donde buscaremos por la palabra **certificate**
![[Pasted image 20260408175312.png]]
###### Haremos un **follow tcp stream** para recomponer los datos y buscar el que nos interesa
![[Pasted image 20260408175353.png]]
![[Pasted image 20260408175414.png]]

----------
###### Esta siguiente me ha costado un poco porque me faltaba una pieza importante del puzzle, en este caso nos vamos a enfrentar a **cobalt strike** teniendo en cuenta que se suele dar en los puertos **80** y **8080** desde la pestana conversations
![[Pasted image 20260408184158.png]]
![[Pasted image 20260408184223.png]]
![[Pasted image 20260408184237.png]]
###### Confirmamos usando la herramienta **virus total**
![[Pasted image 20260408184312.png]]
![[Pasted image 20260408184350.png]]

----------------------------------------
![[Pasted image 20260408185428.png]]
###### En este caso lo que queremos es buscar el host de la ip que hemos encontrado relacionado con cobalt strike. Ademas de la ip vamos a incluir tambien el protocolo que nos interesa que es el **http**
![[Pasted image 20260408185556.png]]

--------------------------
![[Pasted image 20260408185701.png]]
###### Vamos a buscar la informacion en este caso desde **virus total**
![[Pasted image 20260408185749.png]]

------------------------
![[Pasted image 20260408190302.png]]
###### Vamos a buscar por peticiones **POST** 
![[Pasted image 20260408190343.png]]

----------------------
![[Pasted image 20260408191316.png]]
###### En este ejercicio lo que necesitamos son varios datos, en el caso anterior hemos localizado el equipo infectao, en este nos pregunta sobre los datos que hemos enviado desde ese mismo equipo. Lo primero sera localizar la ip e nuestro equipo **10.9.23.102** y en el filtro lo que haremos es buscar por el metodo **POST** 
![[Pasted image 20260408191526.png]]
###### Usamos nuestra opcion preferida **Follow -> HTTP stream** y visualizamos el contenido 
![[Pasted image 20260408191627.png]]
###### Debemos fijarnos bien porque de primeras nos podemos confundir, en el metodo **POST** podemos ver que no es ningun directorio sino codigo malicioso.

------------------------
![[Pasted image 20260408191933.png]]
![[Pasted image 20260408191953.png]]

--------------------------
![[Pasted image 20260409144254.png]]
###### Esta informacion la podremos encontrar facilmente en el boton **Follow -> HTTP stream** 
![[Pasted image 20260409144343.png]]

---------------------------
![[Pasted image 20260409145524.png]]
###### En este caso como la informacion clave que tenemos de la pregunta es **api** y **dns** es por las palabras clave que vamos a filtrar
![[Pasted image 20260409145613.png]]

-----------------------------------
![[Pasted image 20260409150230.png]]
![[Pasted image 20260409150253.png]]
