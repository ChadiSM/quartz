
---------
![[Pasted image 20260608172107.png]]

![[Pasted image 20260608173029.png]]
###### Nos movemos a **Brim** para ffiltrar por lo que tenemos que en este caso en el propio enunciado nos chivan que estamos buscando un **troyano**
![[Pasted image 20260608173139.png]]

![[Pasted image 20260608173210.png]]
###### Igual que en el ejemplo anterior vamos a usar una de las palabras clave que podemos extraer del enunciado
![[Pasted image 20260608173303.png]]

![[Pasted image 20260608173600.png]]
![[Pasted image 20260608173611.png]]

![[Pasted image 20260608174747.png]]
###### Tenemos la **IP** relacionada al ataque asi que para tener mas informacion podemos ir a **wireshark** y filtrar por esa **IP** en busca de informacion como por ejemplo el nombre del archivo adjunto.
![[Pasted image 20260608174954.png]]
###### Ya tenemos el nombre del archivo, volvemos a **Brim** para acabar de recabar la informacion necesaria para responder a la pregunta
![[Pasted image 20260608175037.png]]
###### Disponemos de 3 alertas relacionadas, hacemos doble clic sobre **HTTP**
![[Pasted image 20260608175114.png]]
![[Pasted image 20260608175129.png]]

![[Pasted image 20260608175456.png]] 
###### Para esta pregunta necesitamos el **hash** relacionado al binario malicioso. En la misma busqueda que hicimos para la preugnta anterior habia un log con la etiqueta **files** relacionada al archivo **gap1.cab**  donde encontraremos el **hash** relacionado
![[Pasted image 20260608175630.png]]

![[Pasted image 20260608175730.png]]
###### Mismos logs que antes, podemos hacer clic sobre cualquiera para abrir el menu donde ver toda la informacion del **log**. En la parte superior derecha aparece un boton para ver ese mismo **log** pero desde **wireshark** 
![[Pasted image 20260608175839.png]]
![[Pasted image 20260608175913.png]]
###### Hacemos un **Follow HTTP Stream** para ver el contenido del paquete y desde ahi podremos ver el **User Agent**



![[Pasted image 20260608183926.png]]
###### Para esta pregunta vamos a filtrar por **http** para ver quien tuvo una conexion directa con nuestro sistema
![[Pasted image 20260608183913.png]]
![[Pasted image 20260608184023.png]]
![[Pasted image 20260608184040.png]]
###### Si nos fijamos en la captura relacionada a las conexiones de red podemos ver un tercer dominio llamado **ec.atdmt.com** pero al verificarlo por **virus total** nos muestr lo siguiente 
![[Pasted image 20260608184143.png]]
###### Asi que podemos suponer que es un falso positivo al ver  unicamente **1** de **91** lo han considerado malicioso.



![[Pasted image 20260608185641.png]]
###### Desde **Brim** podemos usar la opcion **Suricata Alerts by Category**
![[Pasted image 20260608185759.png]]
###### Ahi podremos ver un menu que sera el siguiente
![[Pasted image 20260608185819.png]]
###### La pregunta nos dice claramente **Not suspicious Traffic**, podemos hacer doble clic y una vez mas doble clic en la opcion **pivot to logs**
![[Pasted image 20260608185919.png]]
![[Pasted image 20260608185934.png]]

![[Pasted image 20260608190117.png]]
###### Nos preguntan por la primera **IP** que encontramos en la pregunta anterior, iremos a **Virus Total** donde usaremos esa misma **IP** para ver con que dominios se ha relacionado y las compararemos con las que tengamos en nuestros logs que seran las que habran hecho contacto con nosotros 
![[Pasted image 20260608190229.png]]
![[Pasted image 20260608190251.png]]
###### En **Brim** tenemos la opcion **Unique DNS Queries** ahi podremos ver los **dominios** que han tenido contacto con nuestra red y ademas ahi podremos comparar con la captura anterior y verificar cual dominio es malicioso y cual no
![[Pasted image 20260608190424.png]]

![[Pasted image 20260608191600.png]]
###### Empezamos por filtrar desde **Brim** la **IP** que nos piden investigar 
![[Pasted image 20260608191631.png]]
###### Leyendo la informacion de los **logs** en el relacionado con **ssl** encontramos el **dominio**
![[Pasted image 20260608191718.png]]

