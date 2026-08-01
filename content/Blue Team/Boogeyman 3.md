
------------
# 📁 Caso de Estudio: Respuesta a Incidentes y Threat Hunting con ELK (Boogeyman 3)

## 📌 Contexto del Incidente
* ###### **Entorno:** Empresa *Quick Logistics LLC* (Infraestructura corporativa monitorizada).
* ###### **Plataforma de Investigación:** SIEM Elastic Stack (Kibana) centralizando logs de eventos de Windows y telemetría avanzada de **Sysmon**.
* ###### **Objetivo:** Identificar, trazar y documentar las nuevas Tácticas, Técnicas y Procedimientos (TTPs) empleadas por el grupo APT "Boogeyman" tras un nuevo compromiso detectado en la red.

---

## 🛠️ Stack Tecnológico Utilizado
* ###### **SIEM:** Elastic Stack / Kibana (Análisis de logs a gran escala).
* ###### **Telemetría Host:** Sysmon (System Monitor) para la auditoría de creación de procesos (Event ID 1), conexiones de red (Event ID 3) y modificaciones de archivos.
* ###### **Metodología:** Framework MITRE ATT&CK para el mapeo de las fases del ataque (Acceso Inicial, Ejecución, Persistencia, Evasión de Defensas).

---

## 🗺️ Mapa de Ruta de la Investigación (Plan de Caza)
###### Para destripar este incidente sin perderse en el ruido del SIEM, se dividirá la investigación en los siguientes vectores lógicos:
 1.   📧  **Fase de Acceso Inicial:** Identificación del vector de entrada (Phishing, ejecución de adjuntos, macros o enlaces).
2. ⚙️ **Fase de Ejecución y Evasión:** Análisis de árboles de procesos anómalos nacidos de aplicaciones de usuario (Living off the Land).
3. 🔒 **Fase de Persistencia:** Localización de mecanismos de mantenimiento de acceso (Tareas programadas, claves de registro, servicios espurios).
 4. 🌐 **Fase de Comando y Control (C2):** Identificación de IPs/Dominios de infraestructura atacante y beaconing.

---

###### Comenzamos filtrando por el documento que nos ofrecen en el informe 
![[Pasted image 20260519185000.png]]
###### Como podemos sospechar que la extension al ser **windows** que aparece oculta por defecto sea distinta a **pdf** vamos a usar unicamente el nombre sin extension
![[Pasted image 20260519185907.png]]
###### La busqueda nos devuelve **4 hits** asi que iremos al primero para analizar la primera conexion o relacion con el archivo sospechoso.
###### Aqui vemos el archivo malicioso que en realidad es una aplicacion **.hta**  ejecutada de forma nativa por **mshta.exe** fuera del sandbox del navegador lo que permite al atacante ejecutar codigo vbscript-jscritp con acceso directo al ssitema. **Tecnica MITRE ATT&CK T1218.005-MSHTA** 
![[Pasted image 20260519190320.png]]
###### Tambien ese log es el que inicia el **stage 1** y por tanto la respuesta a la primera pregunta
![[Pasted image 20260520123728.png]]
![[Pasted image 20260520123749.png]]



![[Pasted image 20260520123646.png]]
###### El siguiente log es la respuesta a la pregunta ya que en el mismo se implanta otro nuevo archivo haciendo uso de **xcopy**
![[Pasted image 20260520123847.png]]
###### Para corroborar la correlacion entre ambos logs vemos que el **ProcessId** ya no es **6392** si no que ahora **6392** es el **ParentProcessId** .

###### Continuando con los **logs** relacionados y siguiendo el hilo encontramos en el ultimo **log** una **tarea** creada
![[Pasted image 20260520125637.png]]
![[Pasted image 20260520125715.png]]
###### La relacion podemos confirmarla con **ParentCommandLine** y **ParentProcess**

![[Pasted image 20260520132328.png]]
###### Ahora lo que he hecho ha sido filtrar por el usuario infectado **evan** y el **event id 3** que son las conexiones **activas**. Sabemos la hora en la que el **stage 1** comenzo por lo tanto una vez filtramos por los datos que conocemos vamos a los logs justamente posteriores
![[Pasted image 20260520132500.png]]
###### Si nos fijamos hay varios detalles, como que el **ProcessGuid** es el mismo que **stage 1** el campo **DestinationHostname** esta vacio asi que no esta resolviendo a ningun dominio lo que nos haria sospechar.

![[Pasted image 20260521182127.png]]
###### Si nos fijamos en la pregunta nos dice que el atacante se da cuenta de ser **local administrador** por tanto tuvo que ejecutar un comando el cual le dijera quien es, probamos filtrando por **whoami**
![[Pasted image 20260521182247.png]]
###### En la captura superior podemos tener claro que es hijo del proceso sospechoso por el **ParentCommandLine** el cual lo relaciona directamente con **rundll32.exe** que el atacante uso para subir su libreria ademas de **review.dat**. Otro dato importante es **integrity level** que esta en **medium** por tanto aun no tiene privilegios maximos. Seguimos el hilo de logs y vemos lo siguiente
![[Pasted image 20260521182442.png]]
###### Aqui vemos claramente como el atacante uso **fodhelper.exe** que es un binario legitimo de windows encargado de gestionar y facilitar la instalacion de las funciones bajo demanda.

![[Pasted image 20260521183416.png]]
###### Antes buceando por los logs le eche un ojo a una cosa que me llamo la atencion y es **mimikatz** una herramienta  para extraer credenciales, por lo que filtro por la herramienta e incluyo como columna **powershell.file.script_block_text** para ver el comando en texto claro
![[Pasted image 20260521183711.png]]

![[Pasted image 20260521184236.png]]
###### Siguiendo el hilo del log donde se descarga **mimikatz** un par de logs despues encontramos la respuesta a nuestra pregunta 
![[Pasted image 20260521184325.png]]

![[Pasted image 20260522225350.png]]
###### En este caso lo que haremos sera usar el **hostname** como filtro para ver que hizo ese equipo en concreto los momentos posteriores a que obtuviera las credenciales
![[Pasted image 20260522225648.png]]
###### La captura superior es el mismo log de la respuesta anterior, como queremos saber que hizo la **powershell** que lanza ese log filtramos con ese dato y la propia **powershell**
![[Pasted image 20260522225750.png]]
![[Pasted image 20260522225810.png]]

![[Pasted image 20260522232115.png]]
###### Con el mismo filtro el primer log nos dice que el usuario que esta suplantando el atacante es **itadmin** 
![[Pasted image 20260522232214.png]]
###### Siguiendo ese carrusel de **logs** vamos a encontrar un log bastante similar 
![[Pasted image 20260522232317.png]]
###### En la imagen podemos ver tanto la contraseña de **allan.smith** en texto claro como la evidencia en el **ParentCommandLine** que muestra el comando original que inició la sesión.

![[Pasted image 20260522232857.png]]
###### En el mismo log podemos ver la linea de **CommandLine** que contiene toda la informacióin incluido el nombre del **host**
![[Pasted image 20260522233857.png]]

![[Pasted image 20260522233636.png]]
###### En este caso de la respuesta anterior tenemos el nombre por tanto usaremos
![[Pasted image 20260522233721.png]]
###### Nos movemos a los momentos posteriores del log anterior, podemos ver el **CommandLine** con el **whoami** que buscabamos ademas de la hora y la respuesta en **ParentImage**.

![[Pasted image 20260522234509.png]]
###### Sabemos que las credenciales fueron volcadas en la segunda máquina por lo que usaremos su **hostname** ademas del **event code 1** para ver la creación de procesos y los comandos que se ejecutarón 
![[Pasted image 20260522234615.png]]
![[Pasted image 20260522234708.png]]

![[Pasted image 20260523001501.png]]
###### Comenzamos filtrando por el **event windows 4624** que es para inicios de sesión y guiandonos siempre por las horas de los logs anteriores fitramos para ver qué pasó después de que el atacante consiguiera hacerse pasar por **administrator** mediante **pth**.
![[Pasted image 20260523001245.png]]

###### Encontramos el **log** y vemos que **Logon type** es **3** por lo que es una conexión através de la red.
![[Pasted image 20260523001316.png]]
###### En el mismo log buscamos el **host.name** al que se haya logeado para poder ver qué hizo ese equipo
![[Pasted image 20260523001330.png]]
![[Pasted image 20260523001751.png]]
![[Pasted image 20260523001731.png]]


![[Pasted image 20260523001956.png]]
###### Usando el mismo filtro anterior ya que el atacante no se ha movido de máquina añadimos un **winlog.event_id:1** para ver unicamente los procesos creados
![[Pasted image 20260523002033.png]]
![[Pasted image 20260523002055.png]]









###### Filtrando por el usuario **allan.smith** podemos ver que el usuario en algun momento uso la herramienta **mimikatz** y eso merece una investigacion
![[Pasted image 20260519161250.png]]
###### Leyendo el primer log encontramos una cadena en **base64** que vamos a decodificar
![[Pasted image 20260519165421.png]]
###### Si nos fijamos esta intentando suplantar un **user-agent** pero tambien vemos que dentro de la cadena previa en **base64** ha introducido otra cadena 
![[Pasted image 20260519165559.png]]
###### Una vez decodificamos la siguiente cadena **base64**  nos descubre lo que podria ser un dominio, seguramente el usado para **C2** y enviarle ordenes a nuesta maquina.
![[Pasted image 20260519164933.png]]
![[Pasted image 20260519170642.png]]


![[Pasted image 20260521123704.png]]
###### En este caso lo que voy a hacer es filtrar por el nombre del usuario infectado **evan.hutchinson** y el **event id 3** para auditar las conexiones de red activas, al analizar los resultados podemos confirmar que el proceso se salta la resolucion **DNS** e interactua directamente con una **IP** publica externa.
![[Pasted image 20260521123751.png]]
![[Pasted image 20260521123809.png]]
###### Tenemos muchas conexiones a la **IP** que se muestra en pantalla, si analizamos mas el log podemos ver mas informacion 
![[Pasted image 20260521123918.png]]
###### Podemos ver la relacion en **Image** ya que es **rundll32** que el atacante uso para su ataque. **DestinationHostname** esta vacio por lo que no esta resolviendo realmente a ningun lado, **beacon** confirmado.


