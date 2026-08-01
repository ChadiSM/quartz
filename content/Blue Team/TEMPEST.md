
-------------

![[Pasted image 20260509232248.png]]
![[Pasted image 20260509232312.png]]

![[Pasted image 20260509232416.png]]
![[Pasted image 20260509232411.png]]

![[Pasted image 20260509232425.png]]
![[Pasted image 20260509232437.png]]

##### Tenemos el siguiente escenario:
![[Pasted image 20260509234140.png]]
##### **-** Initial Access **-** Malicious Document.

###### Filtramos por **.doc** y buscamos una descarga sospechosa en este caso es **winword** descargando un archivo.
![[Pasted image 20260509234202.png]]

![[Pasted image 20260509234335.png]]
![[Pasted image 20260509234349.png]]

![[Pasted image 20260510001127.png]]
###### Para esta pregunta hemos copiado el **PID 496** y lo hemos usado para filtrar, ordenamos las columnas en orden de tiempo y filtramos. Siguiente el hilo buscamos el **event22** relacionado con las **conexiones dns**.
![[Pasted image 20260510001228.png]]

![[Pasted image 20260510002503.png]]
###### En este caso hemos seguido el hilo del **PID 496** 
![[Pasted image 20260510002807.png]]


![[Pasted image 20260510004130.png]]
###### Para esta pregunta vamos a investigar, nos fijamos que quién lanza el comando es **msdt.exe**
![[Pasted image 20260510004229.png]]
![[Pasted image 20260510004209.png]]

------------------

###### **-** Initial Access **-** Stage 2 execution.
![[Pasted image 20260510135756.png]]
###### Nos ayudamos de la guia de investigación y empezaremos por decodificar en **base64** que nos comenta para ver qué hizo el atacante 

![[Pasted image 20260510143550.png]]
###### Vamos a buscar donde está ese archivo **update.zip** e importante buscar un **event code 11** que se refiere a la creaciónd de archivos.
![[Pasted image 20260510143637.png]]

![[Pasted image 20260510145729.png]]
###### Como el enunciado nos habla de persistencia y de un proceso que se ejecuta cada vez que el usuario inicia sesión vamos a buscar por **event code 1**. Buscamos un log con el **parent image** sea **explorer.exe**, que tenga un comportamiento sospechoso.
![[Pasted image 20260510145945.png]]
###### Conseguimos nueva información como un dominio nuevo **phishteam.xyz** y un nuevo binario que investigar **first.exe** 

![[Pasted image 20260510150910.png]]
###### Buscamos un **event id 1** que tenga como **parentline** el comando de la captura anterior para confirmar la relación de ambos logs 
![[Pasted image 20260510151136.png]]


![[Pasted image 20260510152603.png]]
###### Para este ejercicio lo que necesitamos es seguir el hilo de **first.exe** y encontramos además de la conexión al dominio **phishteam.xyz** una conexión más al dominio **resolvecyber.xyz**. 
![[Pasted image 20260510152724.png]]
###### Voy a copiar la **IP** y vamos a filtrar por ella para encontrar el **event code 3** que contiene la información de **dns query** . Podemos confirmar que es nuestro log por el usuario, el campo **image:** coincide con el binario **first.exe** y claro la **IP**.
![[Pasted image 20260510152921.png]]

![[Pasted image 20260510154725.png]]
###### Aquí vamos a correlacionar los eventos vistos previamente en **event viewer** y lo que encontramos en **Brim**. Comenzamos filtrado por el dominio malicioso que hemos encontrado previamente **phishteam.xyz** entre las peticiones podemos ver una cronologia previa a que **update.zip** y **first.exe** se hayan descargado, si nos fijamos en el **user-agent** podemos ver que en varias peticiones nos encontramos algo que ya vimos en los logs de **sysmon**
![[Pasted image 20260510154941.png]]
###### Si recordamos en **sysmon** vimos que fue **winword** el encargado de descarcar **index.html** por tanto, nos estamos enfrentando a un **Remote Template Injection** donde el **.doc** no contiene el virus sino una plantilla remota que apunta al html malicioso. Para confirmar podemos leer el **CVE** relacionado donde comentan el uso de **html embebido**
![[Pasted image 20260510160051.png]]

![[Pasted image 20260510162413.png]]
![[Pasted image 20260510162431.png]]

![[Pasted image 20260510162457.png]]
![[Pasted image 20260510162511.png]]

![[Pasted image 20260510162558.png]]
![[Pasted image 20260510162550.png]]

--------------

##### Discovery Internal Reconnaissance:

###### Para comenzar lo que vamos a hacer es ir decodificando todas las **url** para ver qué ha hecho el atacante.
![[Pasted image 20260510170834.png]]
![[Pasted image 20260510170757.png]]
###### Vamor a ir probando una por una hasta que encontramos esta que nos devuelve algo interesante 
![[Pasted image 20260510170823.png]]


![[Pasted image 20260512150009.png]]
###### Para enfrentarnos a esta pregunta debemos saber qué hilo tenemos que seguir así que vamos a **Brim**
![[Pasted image 20260512150049.png]]
###### Estos son los binarios  maliciosos que usó el atacante por lo que vamos a empezar por **ch.exe** ya que **first.exe** ya lo hemos analizado.
![[Pasted image 20260512150133.png]]
###### Nos dirigimos a **sysmon** para ver qué hace o ha hecho **ch.exe**
![[Pasted image 20260512150500.png]]

![[Pasted image 20260512151719.png]]
###### Justamente el log de la captura previa a este ejercicio es el log relacionado con la reverse shell y más abajo nos aparece el **SHA256** 
![[Pasted image 20260512151843.png]]

![[Pasted image 20260512151944.png]]
###### El **hash** obtenido lo usamos en **virus total** para ver de qué trata
![[Pasted image 20260512152022.png]]

![[Pasted image 20260512163512.png]]
###### Para este ejercicio debemos preguntarnos como se listan puertos en **windows** así que hacemos una búsqueda rápida 
![[Pasted image 20260512163549.png]]
###### Nuestro objetivo es ligar el **log de sysmon** con la petición en **Brim** para verl el resultado de dicho comando, por lo que vamos a empezar por **sysmon** y filtramos por **netstat**
![[Pasted image 20260512163646.png]]
###### Encontramos el log sospechoso, usamos **la hora** para ir **Brim** y encontrar la petición exacta relacionada a este log
![[Pasted image 20260512163743.png]]
###### Si nos fijamos las horas coinciden así que vamos a traducir esa linea en **Base64** a algo legible para nosotros usando **CyberChief**
![[Pasted image 20260512163833.png]]
###### Por qué es el puerto 5985 la respuesta **?** Porque es el puerto que se usa para **WinRm** (**Windows Remote Management**) 

-------------

##### Privilege Escalation - Exploiting Privileges.

###### Vamos a pasar a la fase de escalada de privilegios, nos preguntan lo siguiente 
![[Pasted image 20260512165620.png]]
###### Si nos guiamos por **Brim** podemos ver el nombre del binario del que nos hablan, vamos a filtrar en **sysmon** para ver su **hash** y tambien analizar más a fondo el binario y su comportamiento.
![[Pasted image 20260512165659.png]]
###### El log que debemos buscar debe tener como **image** el binario **spf.exe** que es el que queremos investigar
![[Pasted image 20260512165822.png]]
###### Vemos que el usuario coincide, binario y nos da el nombre del siguiente binario **final.exe**

![[Pasted image 20260512170228.png]]
###### Como con el **hash** anterior y siempre que investiguemos uno debemos ir a páginas como **virus total** en mi caso para ver a qué nos estamos enfrentando
![[Pasted image 20260512170309.png]]

![[Pasted image 20260512171842.png]]
###### Aquí hay dos maneras de responder, podríamos ir a **Brim** donde veíamos comandos y entre ellos uno que era **whoami /priv** para ver los privilegios o también podemos buscar información sobre el binario malicioso que hemos encontrado **spf.exe**
![[Pasted image 20260512171950.png]]

 ![[Pasted image 20260512172521.png]]

###### Esto ya lo vimos en el flujo de peticiones en **Brim**
![[Pasted image 20260512172550.png]]

--------------

##### Actions on Objetives:

![[Pasted image 20260512174207.png]]
###### Nos preguntan por qué usuarios han sido creados, yo lo que he hecho es buscar el log inicial de **final.exe** copiar el **ProcressGuid** para ver a todos sus hijos.
![[Pasted image 20260512174259.png]]
![[Pasted image 20260512174331.png]]

![[Pasted image 20260512174902.png]]

![[Pasted image 20260512174849.png]]

![[Pasted image 20260512175102.png]]
###### Estos apartados los vamos a trabajar desde **Brim** sacando de ahí la cadena en **Base64** y luego en **CyberChief** sacamos en texto claro la información
![[Pasted image 20260512175146.png]]

