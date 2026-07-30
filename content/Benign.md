
-----------
##### Información relevante para el caso:
![[Pasted image 20260509134429.png]]
###### De la lista podemos deducir quién usará qué y el por qué por tanto tendremos en cuenta los puestos de cada trabajador. 

###### En la primera cuestión nos preguntan sobre quién de recursos humanos está usando tareas programas, vamos a filtrar por tareas y por los trabajadores de **HR**
![[Pasted image 20260509134404.png]]
###### Filtramos de forma que usamos la información que tenemos, los nombres del departamento de recursos humanos y el servicio sospechoso.
![[Pasted image 20260509135151.png]]

![[Pasted image 20260509140412.png]]
###### Para esta pregunta me ha costado un poco porque no veía la evidencia bien, primero creamos una lista filtrando por **UserName** para ver la totalidad de la que disponemos. Despues de echar un vistazo existe una cuenta con **1** única conexion usando tecnicas de masquerading para pasar desapercibida.  No es **Amelia** sino **Amel1a**.
![[Pasted image 20260509140823.png]]

![[Pasted image 20260509141643.png]]
###### Tenemos información valiosa, el atacante usa un **LOLBIN** que se refiere a una herramienta legal de **windows** y además nos adelanta que ha descargado algo por tanto tenemos como pista el protocolo **HTTP** que usaremos para filtrar nuestra información. Como antes filtramos por lo usuarios del departamento **HR** y el protocolo **HTTP**.
![[Pasted image 20260509141822.png]]

![[Pasted image 20260509141902.png]]
###### En la misma captura anterior podemos ver el **lolbin** que usa el atacante para hacer legitimo su ataque. 
![[Pasted image 20260509143838.png]]

![[Pasted image 20260509143959.png]]
![[Pasted image 20260509144012.png]]

![[Pasted image 20260509144040.png]]
![[Pasted image 20260509144050.png]]

![[Pasted image 20260509144117.png]]
![[Pasted image 20260509144126.png]]

![[Pasted image 20260509152637.png]]
###### Nos lanzamos hacia el **CommandLine** para ver qué hace exactamente la url
![[Pasted image 20260509152710.png]]

