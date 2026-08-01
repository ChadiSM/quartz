
-------------------------

![[Pasted image 20260624161539.png]]
![[Pasted image 20260624161620.png]]
![[Pasted image 20260624162244.png]]
![[Pasted image 20260624162343.png]]


![[Pasted image 20260624163658.png]]
![[Pasted image 20260624165634.png]]
![[Pasted image 20260624164017.png]]
![[Pasted image 20260624164026.png]]
![[Pasted image 20260624164055.png]]


![[Pasted image 20260624165647.png]]
![[Pasted image 20260624172322.png]]
![[Pasted image 20260624172351.png]]

![[Pasted image 20260624232843.png]]
![[Pasted image 20260624232922.png]]
![[Pasted image 20260624232906.png]]


![[Pasted image 20260624234853.png]]
![[Pasted image 20260624234907.png]]

![[Pasted image 20260629122119.png]]
![[Pasted image 20260629122214.png]]
![[Pasted image 20260629122148.png]]

###### Filtrando por el método **smtp** para ver todo lo relacionado al intercambio de correo y filtrando por quién queremos investigar podemos encontrar la información necesaria para responder a la pregunta.

![[Pasted image 20260629123541.png]]
###### Queremos ver la mensajería relacionada a **Amber** con el competidor el cual ya sabemos cual es su email
![[Pasted image 20260629123739.png]]
![[Pasted image 20260629123820.png]]
![[Pasted image 20260629124359.png]]


![[Pasted image 20260629145502.png]]
![[Pasted image 20260629150044.png]]
![[Pasted image 20260629150106.png]]

![[Pasted image 20260629163804.png]]
###### Filtramos usando la información que necesitamos y sabemos del enunciado
![[Pasted image 20260629163912.png]]
###### **Event Code 1** para ver el log dónde se creó el proceso implicado en la instalación del navegador.
![[Pasted image 20260629163957.png]]

![[Pasted image 20260629164827.png]]
###### Al preguntarnos por una **IP** debemos cambiar nuestro **sourcetype** ya que buscamos conexiones salientes y entrantes con nuestro sistema via **HTTP**.
![[Pasted image 20260629164914.png]]
![[Pasted image 20260629165917.png]]
###### Existe una **IP** parecida pero lo que nosotros buscamos es con quién se está conectando nuestro servidor, nos interesa la **IP pública** que se encuentre en el campo **dest_ip**

![[Pasted image 20260629170425.png]]
![[Pasted image 20260629170432.png]]
###### Una vez hemos filtrado por lo que sabemos, nos fijamos en la barra lateral izquierda dónde buscaremos el campo **dest_ip** apra ver qué **IP´s** han interactuado con **brewertalk**
![[Pasted image 20260629170531.png]]
###### Las 4 primeras conocemos su origen por la respuesta anterior, únicamente nos queda la última **IP**

![[Pasted image 20260629171355.png]]
![[Pasted image 20260629171403.png]]
###### Usamos **table**  para que nos devuelva una tabla con **uri_path** como dato en la tabla ademas de **dedup** para eliminar repeticiones de una misma **uri_path**, filtrando el ruido legitimo del sistema encontramos: 
![[Pasted image 20260629171515.png]]

![[Pasted image 20260629173141.png]]
![[Pasted image 20260629173206.png]]
![[Pasted image 20260629173229.png]]

![[Pasted image 20260629231228.png]]
###### Al hablarnos de un ataque **XSS** debemos pensar en las etiquetas necesarias para el ataque como **< script >**
![[Pasted image 20260629231349.png]]
![[Pasted image 20260629231408.png]]

![[Pasted image 20260629233814.png]]
###### En el propio log encontramos el **post** con la respuesta 
![[Pasted image 20260629233851.png]]

#### MALLORY
![[Pasted image 20260629235354.png]]
![[Pasted image 20260629235409.png]]

![[Pasted image 20260630010412.png]]
![[Pasted image 20260630010426.png]]
![[Pasted image 20260630010456.png]]

![[Pasted image 20260630210349.png]]
![[Pasted image 20260630210404.png]]
![[Pasted image 20260630210426.png]]
![[Pasted image 20260630210511.png]]
![[Pasted image 20260630210656.png]]

![[Pasted image 20260630210841.png]]
![[Pasted image 20260630210857.png]]
![[Pasted image 20260630210918.png]]
![[Pasted image 20260630211001.png]]
![[Pasted image 20260630211014.png]]
![[Pasted image 20260630211138.png]]
![[Pasted image 20260630211153.png]]
![[Pasted image 20260630211329.png]]
![[Pasted image 20260630211343.png]]

![[Pasted image 20260630211409.png]]
![[Pasted image 20260630211422.png]]

----------------------


![[Pasted image 20260630212657.png]]
![[Pasted image 20260630212712.png]]
###### **smtp** porque lo que queremos leer se encuentra en el email de la victima y continuamos con la extension **.zip**, el campo dentro del log que nos interesa es **attach_filename**
![[Pasted image 20260630212828.png]]
![[Pasted image 20260630212850.png]]

![[Pasted image 20260630213333.png]]
![[Pasted image 20260630213347.png]]
###### Indagamos mas en el archivo sospechoso
![[Pasted image 20260630213427.png]]

![[Pasted image 20260630214003.png]]
![[Pasted image 20260630214020.png]]
###### Usamos la **IP** del atacante que encontramos en respuestas anteriores
![[Pasted image 20260630213956.png]]




