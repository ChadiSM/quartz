
---------------
###### Vamos a trabajar en el caso de un email de **phishing** que ha infectado a una de nuestras trabajadoras. Primero vamos a comenzar por analizar el email sospechoso y vamos a ir ganando información.

##### Metodologia de analisis Email:
#metodologiaAnalisisEmail

- ###### **Quién envía el email**: IP de origen, **SPF**(**Tiene permiso esta ip para enviar correos en nombre de ese dominio?**),**DKIM**(**Una firma digital que asegura que el correo no fue modificado en el camino**)
- ###### **El dominio es legítimo**: Debemos buscar letras cambiadas o dominios. **.xyz**, **.top**,**.zip**
- ###### **A quién va dirigido**: Es un ataque masivo o dirigido **Sperar Phishing**.
- ###### **Qué pide el cuerpo del mensaje**: Urgencias, transferencia de dinero, descargar archivo.
- ###### **Hay adjuntos sospechosos**: **Zip**,**iso**,**lnk**,**html**

![[Pasted image 20260515154418.png]]
![[Pasted image 20260515154432.png]]

![[Pasted image 20260515160040.png]]
![[Pasted image 20260515160052.png]]

![[Pasted image 20260515160904.png]]
###### Aquí vamos a ir paso a paso porque es importante, primero iremos a la parte final del codigo fuente del email dónde encontraremos tanto la información del contenido del email como una linea en **base64** que nos dirá el nombre del contenido
![[Pasted image 20260515161018.png]]
###### Nos vamos a **CyberChief**, primero decodificamos de **Base64** y después usaremos la opcion **unzip**
![[Pasted image 20260515161203.png]]
![[Pasted image 20260515161215.png]]

![[Pasted image 20260515161255.png]]
![[Pasted image 20260515161306.png]]

![[Pasted image 20260515162906.png]]
###### Aquí vamos a comenzar por recuperar el texto en formato **base64** del que hablabamos antes, creamos un archivo llamado **invoice.zip**
![[Pasted image 20260515163249.png]]
###### Decodificamos el contenido de **invoice.zip** que está en **base64** y lo pasamos al archivo **archivo_real.zip**. Hacemos un **unzip** del archivo final y nos va a dar el **.lnk** que queremos analizar.
![[Pasted image 20260515163400.png]]
###### Usamos **lnkparse** para analizar los metadatos de un acceso directo de windows que es **.lnk**
![[Pasted image 20260515163435.png]]


##### Logs Powershell:
#logsPowershellFiltrar
- ###### En este apartado lo que vamos a analizar son los **logs de poweshell** en este caso el archivo **powershell.json** que contiene los registros de lo que se ejecutó en la máquina. 
- ###### Usaremos **jq** al final del comando **cat** para leer el archivo y que éste se vea llamativo y sea sencillo de leer.
- ###### Podemos usar filtros con **contains** y buscar por palabras clave.
- ###### Es **importante** borrar el ruido de los logs ya que powershell creará muchos.

###### **Red Flags**:
- ###### **IEX/Invoke-Expression**: Significa '**ejecuta esto que acabo de descagrar/descrifrar**'.
- ###### **Net.WebClient/iwr**: Estan cargando algo desde fuera.
- ###### **EncodedCommand**: Una forma de ocultar la actividad maliciosa e indica que debemos investigar mas.
- ###### **$env:tmp**: El atacante esta intentando guardar algo en la carpeta temporal y eso siempre es peligroso.

![[Pasted image 20260515165045.png]]
![[Pasted image 20260515165643.png]]

![[Pasted image 20260515171321.png]]
###### Vamos con la sintaxis de **jq** para filtrar 
![[Pasted image 20260515171452.png]]

 ![[Pasted image 20260515172659.png]]
###### Sabemos que el usuario afectado fue **j.westcott** y tenemos la ruta restante
![[Pasted image 20260515172831.png]]

![[Pasted image 20260515172949.png]]
###### Sabemos por el log anterior que la ruta contenia **Microsoft Sticky Notes** que se usa como blog de notas.
![[Pasted image 20260515173035.png]]

![[Pasted image 20260515173742.png]]
###### En este caso la forma que se me ha ocurrido es filtrar en este cso por el usuario infectado **j.westcott**
![[Pasted image 20260515173846.png]]

![[Pasted image 20260515174855.png]]
###### Para responder a la siguiente pregunta tendremos que ir tirando del hilo, si nos fijamos en la captura anterior el atacante crea una variable **$bytes** que es donde guarda todos los datos que va recopilando, he mantenido el mismo comando pero esta vez buscamos por por la variable en vez de **j.westcott**  para ver la vida de esa variable e historial

![[Pasted image 20260515175057.png]]

![[Pasted image 20260515175303.png]]
###### La misma metodologia que antes, encontramos que usa la variable **hex**, vamos a ver que ha hecho esa variable
![[Pasted image 20260515175412.png]]

##### Tecnica: DNS Exfiltration(**T1048.003**)
- ###### **Herramienta**: nslookup
- ###### **Codificacion**: HEX
- ###### **Ventaja**: Salta firewalls y no requiere de conexion directa.

##### Ahora cambiamos de herramienta, ya hemos visto que paso dentro de nuestro ordenador. Vamos a ver ahora de puertas para afuera con **wireshark**
![[Pasted image 20260515183804.png]]
###### Aqui lo que he hecho es filtrar por la **IP** maliciosa que hemos encontrado, protocolo **HTTP** y he leido las cabeceras
![[Pasted image 20260515183846.png]]

![[Pasted image 20260515185214.png]]
![[Pasted image 20260515185337.png]]

![[Pasted image 20260515192447.png]]
###### Esta pregunta ha sido bastante tediosa porque hemos tenido que filtrar por el puerto que conocemos uso el atacante **8080** y el metodo **POST** con el que nuestro ordeandor infectado le envio la infomacion al atacante. 
![[Pasted image 20260515192601.png]]
###### Aqui tenemos todas las conversaciones donde los datos filtrados tienen un papel importante. Iremos uno a uno haciendo un **Follow HTTP stream** priorizando los que tengan un **length** alto ya que querra decir que contienen mucha informacion. 
![[Pasted image 20260515192542.png]]

###### El resultado aun esta en decimal por lo que tendemos que echar mano de **cyberchief** 
![[Pasted image 20260515192749.png]]


###### Primero vamos a usar **T-shark** para recopilar los datos que necesitamos. Le pedimos que nos devuelva las conexiones salientes y que en el dominio contenga **bpakcaging.xyz**
![[Pasted image 20260515194411.png]]
###### A continuacion nosotros lo que queremos es quedarnos con la parte primera, hasta el primer punto. Lo guardamos en un nuevo archivo 
![[Pasted image 20260515194504.png]]
###### Nos vamos a **CyberChief** y usamos **hexadecimal** para recuperar el archivo original **.kdbx**
![[Pasted image 20260515194205.png]]


![[Pasted image 20260515195305.png]]

![[Pasted image 20260515195349.png]]