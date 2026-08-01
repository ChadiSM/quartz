
-------------
![[Pasted image 20260610154051.png]]

![[Pasted image 20260610154104.png]]
###### Como no tenemos ni idea de dónde se encuentra el **ransomware** en mi caso lo que voy a hacer es ir filtrando pero en vez de añadir nuevos conceptos que buscar lo que le voy a decir es **lo que no quiero** que serán rutas y binarios legitimos. De ésta forma se nos quedaría un filtro tal que así 
![[Pasted image 20260610154228.png]]
###### Esas son todas las rutas que me han ido apareciendo completamente legitimas además de eliminar también los inicios de sesión exitosos que por ahora no nos preocupa
![[Pasted image 20260610154319.png]]
###### Encontramos varias evidencias, la creación del archivo **readme.txt** que nos han mostrado en el ejercicio como prueba de que el ataque ha sido exitoso, un **cmd.exe** que un lugar que no debería **Administrator/Documents** es una ruta sospechosa.

![[Pasted image 20260610154509.png]]
###### En el propio log podemos ver el **EventCode** 
![[Pasted image 20260610154542.png]]

![[Pasted image 20260610155013.png]]
###### Para este ejercicio lo que he hecho ha sido copiar el **ProcessGuid** del log relacionado al **binario malicioso.**  Con ese **ProcessGuid** lo que podemos hacer es ver todo el historial tanto futuro como pasado del log, aplicamos un **sort time**  para poder ver todos los logs orden del primero al último
![[Pasted image 20260610155119.png]]
![[Pasted image 20260610155414.png]]

![[Pasted image 20260610155556.png]]
###### Mantenemos el mismo filtro porque queremos saber **qué** y **dónde** ha creado esos archivos. Lo que sí vamos a añadir en nuestro **EventCode 11** que está relacionado a **la creación de archivos**. En el filtro podemos usar **table CampoABuscar** para filtrar por lo que queramos o nos interese en nuestra investigación, en mi caso quiero ver el campo **TargetFilename**
![[Pasted image 20260610155806.png]]
![[Pasted image 20260610155831.png]]


![[Pasted image 20260610160148.png]]
###### Para ésta investigación lo que se me ha ocurrido es primero filtrar por el **Event Code 4720** que está relacionado a la creación de usuarios para ver quién fue creado en la franja de tiempo donde ya existe actividad sospechosa en el sistema
![[Pasted image 20260610160251.png]]
###### Al tener la suerte de encontrar únicamente 2 logs dónde uno claramente tiene un nombre un tanto peculiar, podemos empezar a filtrar por ese mismo usuario para ver qué hay relacionado a él, ya que para la creación debe existir un proceso con el comando de creación del mismo
![[Pasted image 20260610160418.png]]

###### Ahora que ya tenemos el nombre que queremos investigar empezamos filtrando por el campo
![[Pasted image 20260610160459.png]]
![[Pasted image 20260610160542.png]]

![[Pasted image 20260610162345.png]]
###### Para este ejercicio existe un **Event Code** que es el **8** el cual está relacionado a la creación de subprocesos, guardando tanto la información del proceso original como del proceos hijo
![[Pasted image 20260610162608.png]]
###### Encontramos **2 logs** dónde el primero es el siguiente log 
![[Pasted image 20260610162659.png]]
###### Si tenemos duas sobre si está relacionado o no, podemos fijarnos en el campo **ComputerName** que es el mismo que en log de creación del usuario **securityninja** 
![[Pasted image 20260610162804.png]]

![[Pasted image 20260610163316.png]]
###### En el ejercicio anterior vimos como **powershell** creaba un subproceso **unsecapp.exe** por lo que ese binario es nuestra pista para seguir tirando del hilo, el siguiente log, con el mismo filtro de la pregunta anteriro es justamente lo siguiente que hizo **unsecapp.exe** 
![[Pasted image 20260610163542.png]]

###### Haciendo una búsqueda rápida por internet podemos ver que 
![[Pasted image 20260610163624.png]]
###### Lo que no levantaría sospecha si no hubieramos enriquecido la información obtenida sabiendo que aunque **lsass.exe** es completamente legítimo quién no lo es, es quién invoca la orden a **lsass.exe** que en este caso es el bianrio **unsecapp.exe** que pertenece al atacante como ya vimos.

![[Pasted image 20260610195545.png]]
###### Al preguntarnos por una **web shell** pordemos suponer que necestiamos filtrar por **POST** que usó el atacante para subir la **web shell** y necesitamo información para saber qué extensiones son las más usadas
![[Pasted image 20260610195701.png]]
###### Filtramos por lo que hemos recolectado y después de probar con todas y no funcionar de mis días en red team recuerdo que usaba mucho **.aspx** así que probamos
![[Pasted image 20260610195808.png]]


###### Si quisieramos asegurarnos de que realmente es la **IP** y **binario malicoso** podriamos filtrar tanto por la **10.10.10.2** como por **Event code 3** para ver qué hizo esa dirección con nuestro sistema
![[Pasted image 20260610204046.png]]
###### Ahí podemos ver la correlación
![[Pasted image 20260610204124.png]]

![[Pasted image 20260610204347.png]]
###### Tenemos el nombre del **binario malicioso** y también sabemos que tenemos que buscar **Event Code 1** que es la creación de procesos, teniendo esos dos conceptos en mente vamos a buscar el **Event Code 1** relacionado el **binario**
![[Pasted image 20260610204449.png]]
![[Pasted image 20260610204654.png]]
![[Pasted image 20260610204715.png]]

###### La evidencia es la primera pregunta que hemos resuelto en esta máquina donde ese **cmd.exe** es el ransomware.
