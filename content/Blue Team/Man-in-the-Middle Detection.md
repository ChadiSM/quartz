
----------------------
#### ARP Spoofing
###### Hablamos de **ARP spoofing** cuando nos encontramos dos direcciones **MAC** direcciones fisicas por ejemplo una seria la direccion real de nuestro router y otra el ordenador del atacante reclamando la misma **IP** lo que es sintoma claro de que algo va mal.
###### Existen varios tipos de ataque
- ##### ARP Cache Poisoning: **Es cuando se llena la memoria de la victima de datos falsos para confundirla.**
- ##### Gratuitous ARP: **Se refiere cuando un dispositivo responde sin que nadie le haya preguntado nada, en este caso nuestros dispositivos no han iniciado la conversacion pero hay alguien que si que les esta hablando para manetener el engano y que nuestro ordenador por ejemlplo no vuelva a hablar con el router real**

###### Usaremos **wireshark** como siempre para analizar el caso al que nos enfrentaremos y el codigo sera **arp.opcode = = 2** que es la respuesta o **reply** en un idioma mas sencillo es para ver quien esta reclamando ser propietario de una **IP**. El atacante siempre intentara abusar de las respuestas, en caso de querer ver quien pregunta, cuando y por que deberiamos usar **arp.opcode = =1** y veremos las senales que salen desde nuestro ordenador a la red
###### Otro truco en wireshark es el codigo de error **arp.duplicate-address-detected** 
##### Indicadores de compromiso:
- ###### IP suplantada.
- ###### MAC Real.
- ###### MAC Atacante.
###### Si se da un escenario con estos 3 ingredientes es **ARP spoofing**
#wiresharkARP
![[Pasted image 20260416125219.png]]
###### Si quisieramos filtrar por los **Gratuitous** podriamos hacerlo de la siguiente manera **arp.isgratuitous**
![[Pasted image 20260416125327.png]]
###### Tenemos una **IP** que es **192.168.10.1** que es con la que vamos a trabajar. Primero vamos a buscar por esa misma **IP** y la direccion **MAC** que tiene asociada
![[Pasted image 20260416130549.png]]
###### Filtrando por el protocolo **ipv4** y la **IP** con la que vamos a trabajar podemos detectar dos cosas
- ###### Existen dos direcciones **MAC** trabajando con la misma direccion **IP** 
- ###### Broadcast: **Se refiere que el mensaje se va a enviar a todos los dispositivos de la red loca, se hace para que el resto de dispositivos que aun no esten envenenados actualicen sus tablas ARP con la direccion MAC del atacante** 
###### Usaremos un filtro que nos ayude a encontrar el momento donde se asignan la **MAC** a la **IP** con la que estamos trabajando. _ws.col.NombreColumna contains  nos servira para poder filtrar por lo que queramos en la columna que queramos
![[Pasted image 20260416131655.png]]

###### Nos fijamos en el cambio de **MAC** es el cambio el que queremos investigar, por tanto, filtraremos por la **IP** afectada y **MAC** sospechosa 
![[Pasted image 20260416132150.png]]
###### Si aun tuvieramos dudas podemos terminar de confiarmar el ataque de la siguiente manera
![[Pasted image 20260416132518.png]]
###### La explicacion es que usando el filtro de duplicados todo lo que aparezca es potencialmente peligroso, en una red segura no apareceria nada. En este caso debemos fijarnos en la columna **source** e investigar a fondo.

##### Analisis de evidencia:
- ###### Herramienta: **wireshark**
- ###### Evidencia: **IP: 192.168.10.1 esta siendo reclamada por una direccion MAC no autorizada**
- ###### Conclusion: **Ataque ARP Poisoning activo y detectado, el trafico de la victima esta siendo redirigido por el atacante**
--------------------------
##### Filtramos por la **IP** que sabemos es legitima y tambien por la direccion **MAC** que sabemos y conocemos como legitima por la investigacion previa.
![[Pasted image 20260416133205.png]]
![[Pasted image 20260416133306.png]]

##### Filtraremos pero esta vez ademas tendremos que ponerle un poco de ojo a los resultados, filtramos por la **IP** y nos fijamos en la columna **source** donde aparece la direccion **MAC** debemos notar el cambio de direccion **MAC** y esa sera la respuesta
![[Pasted image 20260416133404.png]]
![[Pasted image 20260416133540.png]]

##### Filtramos por la **IP** solicitada y le sumamos el al comando **arp.isgratuitous** 
![[Pasted image 20260416133636.png]]
![[Pasted image 20260416133646.png]]

##### Tomamos como filtro **IP** y direccion **MAC** no autorizada
![[Pasted image 20260416133852.png]]
![[Pasted image 20260416133905.png]]

-------------------------
#### DNS Spoofing
#dnsSpoofing
###### Este ataque consiste en hacer creer a nuestro host que la direccion **DNS** a la que intenta acceder es legitima aun habiendo sido redirigido a una direccion que pertenece al atacante. Si el **arp spoofing** era intentar confundir en terminos de aparatos fisicos en este caso se intenta confundir a los ojos y la mente del host victima

##### Indicadores de compromiso:
- ###### Race condition: **El atacante no puede evitar que el servidor dns real al que se le consulta responda pero lo que si puede hacer es enviar su respuesta falsa mas rapido. El ordenador suele aceptar la primera respuesta que llega.** 
	- ###### En wireshark: **Se veran dos respuestas para una misma pregunta o consulta**
- ###### Transaction ID TXID: **Este elemento para el atacante es clave, necesita obtenerlo o interceptarlo para el ataque se de con exito**
- ###### TTL Time To Live: **Los atacantes usan TTL muy bajos de segundos para tener mejor control y maniobra del ataque como cambiar la IP rapidamente.**

###### De la siguiente forma veremos las respuestas salientas de la **ip 8.8.8.8** hacia nuestro servidor 
![[Pasted image 20260416141513.png]]
###### Para empezar nuestra investigacion lo que haremos es filtrar por todas las respuestas que reciban nuestros hosts y buscaremos **ip's** sospechosas.
![[Pasted image 20260416141803.png]]
###### Ahora que hemos encontrado un par de consultas sospechosas podriamos filtrar por el dominio. Usando el filtro por columnas incluyo el dominio asociado a la **ip** sospechosa 
![[Pasted image 20260416142008.png]]
###### Ahora podemos hacerlo de dos formas, la primera es incluir en el filtro o la **ip** legitima o la **ip** no autorizada para saber exactamente a que nos enfrentamos
![[Pasted image 20260416142502.png]]
###### Existe otra forma que es en vez de filtrar por la **IP** sospechosa filtrar por todo lo que no sea la **IP** que sabemos es legitima en nuestro caso **8.8.8.8**
![[Pasted image 20260416143040.png]]

##### Usamos **dns.flags.response = = 1** para ver todas las respuestas **dns** hacia nuestro servidor y tambien **dns.qry.name= = "palabraClave"** donde usaremos el dominio
![[Pasted image 20260416143242.png]]
![[Pasted image 20260416143252.png]]
##### Tan facil como filtrar por todo lo que no sea de la direccion **8.8.8.8**
![[Pasted image 20260416143337.png]]
![[Pasted image 20260416143329.png]]

![[Pasted image 20260416143433.png]]
![[Pasted image 20260416143442.png]]

----------------------------
#### Spotting SSL Stripping In Action
#SSLStripping
###### Cuando hablamos de **SSL Stripping** nos referimos al atacante intentando ver la informacion del host comprometido en texto claro, en vez de comunicarse por **HTTPS** y el puerto **443** donde todo viaja encriptado confunde a nuestro host y se comunica con el por **HTTP** lo que desencripta toda la informacion

##### Indicadores de compromiso y metodologia:
- ###### ARP Spoofing: **Todo comienza con el atacante confundiendo a nuestro host haciendo que una IP legitima se identifique con un MAC ilegitimo del atacante**
- ###### DNS Spoofing: **Una vez el atacante esta dentro se encarga de confundir en una capa mas a nuestro host y le dice que el domino dns google tiene la IP que el atacante controla**
- ###### SSL Stripping: **En el ultimo paso, elimina la parte que cifra la comunicacion HTTPS y puerto 443 para usar el protocolo HTTP y el puerto 80. Desde ahi el atacante podra ver en texto claro todo lo que viaje por el metodo y protocolo mencionados**

###### En este ultimo caso, lo que nos interesa sobretodo es saber y comprobrar que se ha rebajado el nivel de encriptamiento y el protocolo. Lo podemos hacer viendo las conexiones entre el host envenenado y la ip maliciosa con la que hemos trabajado todo el caso de investigacion
![[Pasted image 20260416151052.png]]

![[Pasted image 20260416150455.png]]
###### Si yo le hiciera un **Follow -> HTTP stream** a la segunda consulta **POST** podriamos ver los datos que se hayan enviado en texto claro.
![[Pasted image 20260416150557.png]]![[Pasted image 20260416150824.png]]
![[Pasted image 20260416150840.png]]
![[Pasted image 20260416150900.png]]
![[Pasted image 20260416150909.png]]
