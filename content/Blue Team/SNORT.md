
---------------
#snort 

##### Introduccion:
###### Vamos a hablar de **IDS** intrusion detection system e **IPS** intrusion prevention system
- ###### IDS: 
	- ###### Network Intrusion Detection System(NIDS): **Se centra en la deteccion de anomalias dentro de toda nuestra area de red**.
	- ###### Host-Based Intrusion Detection System(HIDS): **A diferencia del network en este caso se centra y estudia las anomalias ocurridas en un host concreto**

- ###### IPS:
	- ###### Network Intrusion Prevention System (NIPS): **Se centra en la busca de firmas por todo el trafico de la subred, en caso de ver alguna anomalia corta la conexion**
	- ###### Behaviour-based Intrusion Prevention System (Network Behaviour Analysis): **Recibe un entrenamiento previo del comportamiento normal de la red que mas tarde tendra que custodiar. Es excelente para detectar ataques de zero-day porque siempre se saldran del comportamiento normal con el que fue entrenado**
	 - ###### Wireless Instrusion Prevention System(WIPS):**Especificamente disenado para detectar puntos de accesos falsos**
	 - ###### Host-Based Intrusion Prevention System(HIPS): **Esta instalado dentro del ordenador y bloquea procesos o cualquier conexion maliciosa solo para ese equipo**

##### Uso Snort:
```
sudo snort -c /etc/snort/snort.conf -T
```
###### -c: **Para indicarle a snort que archivo debe usar**
###### -T: **Snort leera todo el archivo y nos dira exactamente en que linea nos hemos equivocado antes de que intente ejecutar la configuracion en un entorno real**

##### Flujo de trabajo:
- ###### Editar reglas en el archivo: **sudo nano /ruta/local.rules**
- ###### Validacion de cambios: **sudo snort -c /ruta/snort.conf -T**
- ###### Si todo va correctamente: **sudo snort -q -l /ruta/snort -i eth0 -A console -c /ruta/snort.conf**

------------------

![[Pasted image 20260416193536.png]]
![[Pasted image 20260416193559.png]]

![[Pasted image 20260416193655.png]]
![[Pasted image 20260416193829.png]]
![[Pasted image 20260416193855.png]]

![[Pasted image 20260416194006.png]]
![[Pasted image 20260416193946.png]]
![[Pasted image 20260416194022.png]]

-----------------
#### Snort Sniffer Mode
#snortSnifferMode
![[Pasted image 20260416194159.png]]

- ###### sudo snort -v: **Para echar un vistazo rapido de las comunicaciones**
- ###### sudo snort -vd: **Cuando queremos ver si hay texto plano en el trafico**
- ###### sudo snort -vde: **Combo estandar en analisis. Sirve para ver ips, puertos, MACs y datos**
- ###### sudo snort -X: **Para un analisis profundo cuando hay sospechas y queremos llevar el analisis mas alla y queremos ver si estan ocultando datos raros en las cabeceras.**


###### Primero ponemos a **snort** en modo escucha en este caso con el modo **ASCII**
![[Pasted image 20260416231201.png]]
###### Aqui entre medias hemos ejecutado el comando que nos muestran para simular la red de conexiones que nos encontrariamos un dia normal como **SOC L1**
![[Pasted image 20260416231131.png]]
![[Pasted image 20260416231120.png]]

![[Pasted image 20260416231358.png]]
![[Pasted image 20260416231421.png]]

###### Para el siguiente ejercicio necesitamos ver mas informacion que en el ejemplo anterior por lo que usaremos mismo comando y sumaremos **-X** para poder ver cabeceras
![[Pasted image 20260416231810.png]]
![[Pasted image 20260416231837.png]]


![[Pasted image 20260416231923.png]]
###### Es importante saber el numero de **ACK** y **SEQ** porque nos ayudara en casos como el de un **TCP Hijacking** , con ellos podemos calcular la secuencia logica esperada y por tanto detectar si existen alguien intentando atacarnos 
![[Pasted image 20260416232825.png]]

![[Pasted image 20260416233227.png]]
![[Pasted image 20260416233245.png]]
![[Pasted image 20260416233301.png]]

![[Pasted image 20260417001955.png]]
![[Pasted image 20260417002029.png]]

![[Pasted image 20260417002052.png]]
![[Pasted image 20260417002106.png]]

![[Pasted image 20260417002320.png]]
![[Pasted image 20260417002335.png]]

![[Pasted image 20260417002635.png]]
![[Pasted image 20260417002646.png]]

![[Pasted image 20260417002751.png]]
![[Pasted image 20260417002804.png]]

![[Pasted image 20260417004812.png]]
###### Primero vamos a crear la regla para encontrar el **id** que nos pide el ejercicio
![[Pasted image 20260417004905.png]]
###### Analizamos la evidencia bajo nuestro diccionario de reglas que hemos definido previamente
![[Pasted image 20260417005145.png]]
###### Con el comando **sudo snort -r  snort.evidencia -X** analizamos la evidencia
![[Pasted image 20260417004959.png]]
![[Pasted image 20260417011247.png]]
![[Pasted image 20260417011255.png]]
###### Creamos la regla y lanzamos el archivo **.pcap** del ejercicio contra **snort**
![[Pasted image 20260417011408.png]]
###### Con **snort** leemos la evidencia
![[Pasted image 20260417011448.png]]
![[Pasted image 20260417011501.png]]

![[Pasted image 20260417012457.png]]
![[Pasted image 20260417012507.png]]


![[Pasted image 20260417012622.png]]
![[Pasted image 20260417012603.png]]
![[Pasted image 20260417012638.png]]


![[Pasted image 20260417013238.png]]
![[Pasted image 20260417013037.png]]
![[Pasted image 20260417013248.png]]



#### Comandos Snort:
#snortComandos
##### Leer archivo imprimiendo cada alerta detectada en la terminal gracias a **-A console**
```
sudo snort -c /etc/snort/snort.conf -q -r evidencia.pcap -A console
```

##### Leer las 10 primeras lineas de un archivo con mas detalle 
```
sudo snort -r log.pcap -X -n 10
```

##### Monotorizar en vivo **-i interfaz a escuchar** **-D modo segundo plano**
```
sudo snort -c /etc/snort/snort.conf -i eth0 -l . -D
```

##### Comando validacion configuracion correcta
```
sudo snort -T -c /etc/snort/snort.conf
```

|**Flag**|**Palabra Clave**|**Función SOC L1**|
|---|---|---|
|**`-c`**|**Config**|Ponerle "cerebro" (reglas) a Snort.|
|**`-r`**|**Read**|Analizar el pasado (archivos guardados).|
|**`-i`**|**Interface**|Analizar el presente (tráfico vivo).|
|**`-X`**|**eXtra**|Ver qué hay dentro del paquete (el mensaje).|
|**`-v`**|**Verbose**|Ver las IPs y puertos (solo cabeceras).|
|**`-q`**|**Quiet**|Limpiar la pantalla de basura innecesaria.|
|**`-l`**|**Log**|Guardar la evidencia para el informe legal.|
##### Comandos reglas:
#snortComandosReglas

|**Comando**|**Acción**|**Uso en el SOC**|
|---|---|---|
|**`alert`**|Genera una alerta y guarda el log.|El 90% de tus reglas serán así.|
|**`log`**|Registra el paquete pero no avisa en consola.|Para auditorías de tráfico voluminoso.|
|**`drop`**|Bloquea el paquete (No pasa por la red).|Solo en modo **IPS** para frenar ataques.|
|**`reject`**|Bloquea y envía un error al emisor.|Para "cerrar" conexiones de forma activa.|
#snortComandosProtocolo

|**Comando**|**Descripción**|**Ejemplo de Sintaxis**|
|---|---|---|
|**`tcp` / `udp`**|Protocolos de transporte.|`alert tcp any any -> ...`|
|**`icmp`**|Protocolo de control (pings).|`alert icmp any any -> ...`|
|**`ip`**|Cualquier protocolo basado en IP.|Útil cuando no sabes si es TCP o UDP.|
|**`any`**|Comodín para IP o Puerto.|`any any` (desde cualquier sitio/puerto).|
|**`->`**|Unidireccional.|Tráfico de origen a destino solamente.|
|**`<>`**|Bidireccional.|Captura la ida y la vuelta (la charla completa).|
|**`!`**|Negación (Excepto).|`!192.168.1.1` (Cualquiera menos esta IP).|
#snortComandosPayload

|**Categoría**|**Opción**|**Descripción Técnica**|**Uso Típico en el SOC**|
|---|---|---|---|
|**Identidad**|`sameip;`|Comprueba si IP Origen == IP Destino.|Detectar **Land Attacks** y anomalías de routing.|
|**Identidad**|`id:35369;`|Filtra por un número de identificación IP específico.|Rastrear paquetes exactos en un forense PCAP.|
|**TCP Flags**|`flags:S;`|Solo bandera **SYN** activa.|Detectar intentos de inicio de conexión.|
|**TCP Flags**|`flags:PA;`|Banderas **Push** y **Ack** activas.|Detectar transferencia de datos activa.|
|**TCP Flags**|`flags:F;`|Solo bandera **FIN** activa.|Detectar cierre de conexiones.|
|**TCP Flags**|`flags:0;`|Ninguna bandera activa (**Null Scan**).|Detectar escaneos de puertos sigilosos.|
|**Tamaño**|`dsize:>500;`|Tamaño del payload mayor a X bytes.|Detectar exfiltración de datos o ICMP tunneling.|
|**Tamaño**|`dsize:0;`|Paquete sin contenido (solo cabeceras).|Detectar escaneos o pings de "latido".|
|**Payload**|`content:"GET";`|Busca una cadena de texto (ASCII).|Detectar métodos HTTP, nombres de usuario, etc.|
|**Payload**|`nocase;`|Ignora mayúsculas/minúsculas en `content`.|Evitar que el atacante evada la regla con "gEt".|
|**Flujo**|`flow:established;`|Solo aplica si el TCP Handshake terminó.|Reducir falsos positivos en ataques web.|
|**Control**|`threshold:type limit, track by_src, count 1, seconds 60;`|Limita la cantidad de alertas generadas.|Evitar inundar la consola durante un escaneo masivo.|
|**ICMP**|`itype:8;`|Filtra por el tipo de mensaje ICMP.|`8` es Echo Request (Ping), `0` es Echo Reply.|
|**Red**|`ttl:1;`|Time To Live igual a 1.|Detectar herramientas de mapeo como `traceroute`.|
#snortComandosArchivoConfiguracion

| **Categoría** | **Parámetro / Tag**              | **Valor Ejemplo**  | **Propósito en el SOC**                                 |
| ------------- | -------------------------------- | ------------------ | ------------------------------------------------------- |
| **Red**       | `ipvar HOME_NET`                 | `10.0.0.0/24`      | Define el rango de la red interna protegida.            |
| **Red**       | `ipvar EXTERNAL_NET`             | `!$HOME_NET`       | Define el origen de amenazas (Internet/Externo).        |
| **Rutas**     | `var RULE_PATH`                  | `/etc/snort/rules` | Indica dónde están guardadas las reglas oficiales.      |
| **Rutas**     | `include $RULE_PATH/local.rules` | `(descomentado)`   | **Vital**: Activa tus reglas personales.                |
| **Modo IPS**  | `config daq: afpacket`           | `afpacket`         | Cambia Snort a modo **Inline** para bloquear tráfico.   |
| **Modo IPS**  | `config daq_mode: inline`        | `inline`           | Activa la capacidad de ejecutar acciones `drop`.        |
| **Logs**      | `config logdir:`                 | `/var/log/snort`   | Define dónde se guardará la evidencia de los ataques.   |
| **Prueba**    | `snort -T -c snort.conf`         | `(comando)`        | Verifica que no haya errores de sintaxis en el archivo. |
### Opciones Generales (Gestión)

- **`msg:"texto";`**:  El nombre de la alerta que verás en el panel.
    
- **`sid:100000X;`**: ID único. Recuerda usar números a partir de **1,000,000**.
    
- **`rev:1;`**: Versión de la regla.
    
- **`reference:cve,XXXX;`**: Enlace a la base de datos de vulnerabilidades.

### Opciones de Payload (Contenido del paquete)

- **`content:"texto";`**: Busca una cadena ASCII (ej: `"GET"`, `"admin"`, `"/etc/passwd"`).
    
- **`content:"|00 AA BB|";`**: Busca contenido en **Hexadecimal** (se pone entre tuberías `|`).
    
- **`nocase;`**: Hace que el `content` ignore mayúsculas/minúsculas.
    
- **`offset:X;`**: Empieza a buscar el contenido después de X bytes.
    
- **`depth:X;`**: Busca el contenido solo dentro de los primeros X bytes.
    

### Opciones de Non-Payload (Cabeceras y Red)

- **`id:X;`**: Busca un número de **IP ID** específico (como en tu ejercicio actual).
    
- **`flags:S,A;`**: Busca banderas TCP (S=SYN, A=ACK, P=PSH, F=FIN, R=RST).
    
- **`dsize:X<>Y;`**: Filtra por el tamaño del paquete (Payload size).
    
- **`itype:X;`**: Filtra por el tipo de mensaje ICMP (ej: `itype:8;` es un Echo Request).