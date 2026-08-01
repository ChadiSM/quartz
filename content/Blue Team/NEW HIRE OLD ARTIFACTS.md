
--------------
##### **Dificultad**: Media.

![[Pasted image 20260604150111.png]]
###### A la hora de filtrar he usado la información que nos ofrece la pregunta, estamos buscando un **.exe** y está relacionado con **Web Browser Password Viewer**
![[Pasted image 20260604150223.png]]
![[Pasted image 20260604150243.png]]

![[Pasted image 20260604150348.png]]
![[Pasted image 20260604150402.png]]

![[Pasted image 20260604183117.png]]
###### En la carpeta **Temp** encontramos un binario sospechoso también **IonicLarge.exe** asi que vamos a filtrar por ese binario y que nos devuelva los resultados en una tabla con las columnas **CommandLine,Image,OriginalFilename** este último campo para ver el nombre real del binario.
![[Pasted image 20260604183327.png]]
![[Pasted image 20260604183345.png]]

![[Pasted image 20260604185003.png]]
###### Vamos a usar un filtro donde nos haremos un **stats count by DestinationIp** para ver cuantas interacciones existieron con cada **IP**
![[Pasted image 20260604185114.png]]
![[Pasted image 20260604185059.png]]

![[Pasted image 20260604190057.png]]
![[Pasted image 20260604190045.png]]
![[Pasted image 20260604190112.png]]

![[Pasted image 20260604190400.png]]
![[Pasted image 20260604190426.png]]

![[Pasted image 20260604192856.png]]
###### Vamos a usar un filtro que contenga **powershell** y **Event Code 1** para ver qué comandos se ejecutaron 
![[Pasted image 20260604192946.png]]

![[Pasted image 20260604193251.png]]
![[Pasted image 20260604193345.png]]
![[Pasted image 20260604193402.png]]

![[Pasted image 20260604193610.png]]
###### Usando un filtro simple con la ruta que nos dan de pista a la vez que excluimos de nuestra lista lo que no queremos encontramos el binario
![[Pasted image 20260604193658.png]]
![[Pasted image 20260604193713.png]]

![[Pasted image 20260604194021.png]]
###### Debemos investigar entorno a **dll** por lo que en el filtro lo tendremos en cuenta
![[Pasted image 20260604194118.png]]
###### Con la primera búsqueda nos devuelve muchos logs ademas así que filtramos excluyendo el que tenemos en pantalla **ntdll.dll** porque buscando información por internet podemos leer lo siguiente
![[Pasted image 20260604194232.png]]
###### Por tanto no nos interesa tener en cuenta si es legitimo de **windows**
![[Pasted image 20260604194310.png]]
###### Y ahora sí nos aparecen
![[Pasted image 20260604194341.png]]