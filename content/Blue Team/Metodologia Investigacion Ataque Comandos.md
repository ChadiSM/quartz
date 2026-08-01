
------------
###### Vamos a investigar en esta maquina un ataque, estos son nuestros dispositivos de confianza
![[Pasted image 20260415123045.png]]
###### Empezamos leyendo y analizando el archivo **firewall.log** filtrando por las conexiones bloqueadas, vemos que una misma **IP** ha intentado llamar a muchas puertas.
![[Pasted image 20260415123522.png]]

###### En nuestro caso queremos limpiar el resultado y quedarnos con cuanto movimiento ha hecho cada **IP** 
![[Pasted image 20260415124128.png]]
###### Usamos **cut -d ' '** para definir que las columnas estan separadas por espacios, que de esos espacios nos vamos a quedar con el quinto elemento **-f5** de esa forma nos devuelve el apartado **IP** + **Puerto** y con **cut -d: -f** del resultado anterior volvemos a filtrar y le decimos que queremos tomando como delimitador **:** el primer apartado que seria la **IP** en nuestro caso, con **sort -nr** ordenamos de mayor a menor gracias al **-nr** y finaliza mos con **uniq -c** para que nos devuelva el resultado agrupando todo en valores unicos y **-c** para el conteo de los valores agrupados.
###### Una vez tenemos la **IP** sospechosa lo que queremos como analistas es seguir el rastro asi que investigamos mas a fondo
![[Pasted image 20260415124553.png]]
###### Usamos **grep** para agrupar por el datos que nos interesa en el primer campo y en el segundo por las conexiones permitidas que son las peligrosas
###### Vamos a analizar el archivo **vpn_auth.log** en busca del total de conexiones fallidas que podrian ser sintoma de un **brute froce attack - credential access**
![[Pasted image 20260415125807.png]]
###### Filtramos como antes, esta vez por **FAIL** conexiones fallidas y nos quedamos con los elementos que nos interesan 
###### Tenemos nuestra **IP** sospechosa asi que filtramos por ella ![[Pasted image 20260415125926.png]]

###### Tanto **alice, bob, svc_backup, jsmith** han sido comprometidos mas alla de las pruebas evidentes podemos confirmarlo porque es imposible que todos ellos esten usando la misma IP. Pero vamos a seguir investigando 
###### Antes vimos que despues de muchos **fails** el usuario **svc_backup** gana acceso a exactamente esta hora y con esta ip ![[Pasted image 20260415131221.png]]
###### Asi que nuestro siguiente filtro sera buscando las conexiones aceptadas a esa **IP** y verificamos movimiento lateral en nuestro sistema
![[Pasted image 20260415131327.png]]
###### En nuestro archivo **id_alerts** que simularia nuestro **SIEM** y sus alertas pero en version consola. Tenemos la **IP** que queremos investigar asi que vamos a ver que alertas hay relacionadas
![[Pasted image 20260415132312.png]]

###### Como tenemos mucha informacion vamos a quedarnos con lo importante, **IP atacante y comprometida, tipo de ataque, puertos** en nuestro ejercicio vamos a filtrar por **SMB** para ver los movimientos lateral que haya hecho el atacante
![[Pasted image 20260415132906.png]]

###### Tenemos al atacante y sabemos que se ha movido por nuestro sistema vamos a comprobar si de alguna forma tiene control para **C2** y ha ganado persistencia y tambien la capacidad de ejecutar comandos
![[Pasted image 20260415133644.png]]
###### Hacemos mas legible el resultado para mayor comodidad
![[Pasted image 20260415133725.png]]

###### Tenemos nuestra **IP** sospechosa y vamos a investigarla 
![[Pasted image 20260415134400.png]]
###### Vamos a ver que tipo de alertas tenemos relacionadas con la **IP**
![[Pasted image 20260415135608.png]]
###### Tenemos conexiones a una **IP** externa **198.51.100.77** por lo que la analizamos tambien 
![[Pasted image 20260415140025.png]]

##### Data Exfiltrarion
#dataexfiltration
###### Para comprobar si estamos sufriendo una **data exfiltration** investigamos la **IP** en cuestion buscando todas las conexiones que se haya habido desde el archivo **firewall.log** 
![[Pasted image 20260415141810.png]]
###### Podemos ver que el host infectado esta realizando una cantidad de conexiones absurda por lo que no puede ser nada bueno. Por lo que investigamos mas a fondo nuestro host
![[Pasted image 20260415142015.png]]

---------------------
##### Ejercicios Finales
![[Pasted image 20260415143549.png]]
###### Usamos el boton que se encuentra en el apartado **interesting fields**
![[Pasted image 20260415143626.png]]

![[Pasted image 20260415143750.png]]
###### Lo que he hecho ha sido ir a la pestana **alert** podemos ver el tipo de ellas a las que nos estamos enfrentando 
![[Pasted image 20260415143944.png]]
###### En nuestro caso preguntan por **scan**. Viendo la informacion detallada de la alerta relacionada podemos ver el host contra el que se esta escaneando
![[Pasted image 20260415144033.png]]

![[Pasted image 20260415144957.png]]
###### A la primera respondemos porque ya sabiamos de los ejercicios de consola quien fue vulnerado, ahora filtrando por el usuario vamos a descubrir que **IP** se le asigno despues de logearse
![[Pasted image 20260415145047.png]]
![[Pasted image 20260415145105.png]]
###### Nos quedamos con el primer valor asignado despues de todos los intentos fallidos de inicio de sesion
----------------

![[Pasted image 20260415145520.png]]
###### La primera sabemos cual es por lo que hemos analizado previamente mediante consola y porque es el puerto predefinidio para **SMB**. Ahora para la seguna debemos cambiar de archivo donde estamos buscando, ahora iremos a por **ids_logs**
![[Pasted image 20260415145616.png]]
![[Pasted image 20260415145630.png]]

![[Pasted image 20260415145652.png]]
![[Pasted image 20260415145707.png]]

![[Pasted image 20260415145744.png]]
###### Igual que las anteriores buscamos el ataque e inspeccionamos la informacion que tenemos 
![[Pasted image 20260415145823.png]]







