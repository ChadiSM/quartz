

-------------

![[Pasted image 20260731160326.png]]

****![[Pasted image 20251202201039.png]]

###### Haciendo fuzzing encontramos **backup** por lo que vamos a echar un ojo 
![[Pasted image 20251202201131.png]]

![[Pasted image 20251202201208.png]]
###### Se nos descargan los archivos de un software que usa la web el cual tiene vulnerabilidades a la hora de subir archivos. Buscando POC y herramientas utiles encontramos https://git.rotfl.io/v/CVE-2022-44268.git

![[Pasted image 20251202201607.png]]

###### Siguiendo los pasos del proyecto lo que debemos hacer es usar el comando **cargo run /ruta/a/leer/"** y el resultado lo subimos a la web. En la web la foto que subimos es la de nuestro avatar y se nos muestra por lo que debemos descargarla despues de subirla
![[Pasted image 20251202202332.png]]

###### Descargamos la imagen y vamos con el paso **identify -verbose output.png** yo lo que he hecho es pasarlo a un archivo de texto el resultado para poder usar expresiones regulares y obtener unicamente lo que queremos

#comandoesencial


![[Pasted image 20251202202621.png]]

![[Pasted image 20251202202949.png]]
