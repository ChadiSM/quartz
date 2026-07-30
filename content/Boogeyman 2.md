
--------------------
![[Pasted image 20260518131231.png]]
##### Vamos a repasar primero las herramientas que nos ofrece el laboratorio:
- ###### **Volatility**: Herramienta para el analisis forense de memoria **RAM**.
- ###### **Olevba**: Herramienta para extraer macros de **Microsoft office documents**.

# Boogeyman 2 - Investigación Forense

## 1. Fase de Phishing (Análisis de Correo)
* ###### **Remitente:** * **Asunto:** * **Adjunto Malicioso:** * **Objetivo:** (¿Qué intentaba conseguir el correo?)

## 2. Análisis Estático del Adjunto (Olevba)
* **Herramienta:** `olevba [nombre_archivo]`
* ###### **Hallazgos Clave:** (Copia aquí las URLs, comandos de PowerShell o ejecutables que encuentres dentro de la macro).

## 3. Forense de Memoria (Volatility 3)
* **Fichero de RAM:** `memorydump.raw`
* ###### **Árbol de Procesos Sospechosos:** (Qué proceso levantó a cuál).
* ###### **Conexiones de Red en Memoria:** ## 4. Cronología del Ataque (Timeline)
* ###### [Hora] - Llegada del correo.
* ###### [Hora] - Ejecución del documento.
* ###### [Hora] - Conexión C2 detectada en memoria.

##### CheatSheet Olevba
#CheatSeetOlevbaAnalisisMacrosMicrosoftOfficeDocument 

######  Analizar el archivo y extraer código sospechoso automáticamente

```
 olevba documento_sospechoso.doc
```

##### CheatSheetVolatility
#cheatSheetVolatilityAnalisisMemoriaRam

###### Listar todos los procesos que estaban corriendo
```
vol -f memorydump.raw windows.pslist
```

###### Ver la relacion **Padre-Hijo** (Vital para ver quien levanto el malware).
```
vol -f memorydump.raw windows.pstree
```

###### Ver que comando exacto ejecuto cada proceso (Buscar powershell cmd's).
```
vol -f memorydump.raw windows.cmdline
```

###### Ver las conexiones de red activas en el momento del volcado.
```
vol -f memorydump.raw windows.netscan
```

###### Volcar un proceso sospechoso a un archivo para analizarlo en detalle.
```
vol -f memorydump.raw -o . windows.psscan --pid [PID_DEL_MALWARE] --dump
```

![[Pasted image 20260518140457.png]]
![[Pasted image 20260518140520.png]]

![[Pasted image 20260518140837.png]]
![[Pasted image 20260518140855.png]]

![[Pasted image 20260518141116.png]]
![[Pasted image 20260518141128.png]]

![[Pasted image 20260518145814.png]]
###### Descargamos el archivo adjunto en nuestra carpeta de trabajo y le aplicamos un **md5sum nombreArchivo**
![[Pasted image 20260518145845.png]]

![[Pasted image 20260518150041.png]]
###### Usamos nuestro **hash** recien extraido para investigar en virus total 
![[Pasted image 20260518150114.png]]


![[Pasted image 20260518161525.png]]
###### Vamos a usar **vol** para analizar la siguiente pregunta y ver el arbol de procesos
![[Pasted image 20260518162618.png]]
![[Pasted image 20260518162643.png]]
###### En la captura de arriba podemos ver como **outlook.exe** es donde el usuario recibio el correo malicioso, **winword.exe** abrio dicho adjunto y el mismo **winword.exe** descargo el binario malicioso **updater.exe** ayudandose de **wscript.exe**  es quien finalmente descarga / ejecuta el binario malicioso **updater.exe**. Nos vamos a quedar con el **4260** que es el **PID** del proceso y lo vamos a usar para rastrear dicho binario

![[Pasted image 20260518170241.png]]
###### Como tenemos el **PID 4260** correspondiente al proceso **wscript.exe** vamos a usar **windows.cmdline** para ver que comandos ha ejectuado dicho proceso y asi podemos ver la ruta completa.
![[Pasted image 20260518170354.png]]

![[Pasted image 20260518170620.png]]
![[Pasted image 20260518170700.png]]

![[Pasted image 20260518170911.png]]
###### Sabemos que el binario malicioso se llama **updater.exe** por tanto debemos buscar su **PID**
![[Pasted image 20260518170952.png]]

![[Pasted image 20260518171056.png]]
###### Lo mismo que el caso anterior pero esta vez usando el **PID 6216** que corresponde al **updater.exe** que es el binario malicioso encargado de mantener el **C2** activo.
![[Pasted image 20260518171510.png]]

![[Pasted image 20260518171656.png]]
![[Pasted image 20260518171710.png]]
###### Usamos el comando **netscan** esta vez para ver las conexiones con nuestro sistema y buscamos el binario malicioso que sabemos se llama **updater.exe**
![[Pasted image 20260518171759.png]]

![[Pasted image 20260518172916.png]]
###### En este caso, sabemos que todo empezo con **outlook.exe** porque ahi llego el email con intenciones de **phishing** pero fue **winword.exe** quien descargo en nuestro equipo el **.doc** malicioso, asi que vamos a investigar a **winword.exe** con su **PID 1124**
![[Pasted image 20260518173132.png]]

![[Pasted image 20260518181119.png]]
###### En este caso como es una **tarea** lo que estamos buscando es probable que no encontremos en los registros nada al eliminarse el log una vez creada la tarea. Por eso vamos a usar **strings** para ver todo el contenido en crudo del archivo a la vez que para filtrar usaremos **grep** 
![[Pasted image 20260518181316.png]]
![[Pasted image 20260518181343.png]]

