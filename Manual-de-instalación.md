# Manual de instalación del buscaminas de Iván Gil Martín

## Como se creó el ejecutable .jar

Para componer este ejecutable, he tenido que convertir todas las clases que tenían la extensión .java a la extensión .class y pasarlas a otra carpeta llamada ejecutable (OJO: no se tienen que borrar las clases .java por nada). Para ello he tenido que ejecutar en la terminal de VSCode el siguiente comando: 

<b>javac -cp src/ src/*.java -d ejecutable</b>. 

Después de este paso, toca crear el manifest.mf con las siguientes lineas:

**Manifest-version: 1.0**

**Main-Class: Principal**

Importante dejar una linea vacía después de la última linea escrita y meterlo dentro de la misma carpeta en la que se encuentran los .class, ya que si no hacemos esto, nos dará un error relacionado con el manifest (No existe manifiesto principal). Al final, solo queda crear el archivo .jar con el siguiente comando: 

<b> jar cfm (nombre del archivo).jar manifest.mf *.class</b>

Despues de que se haya creado el archivo .jar, ya se pueden borrar los archivos .class y ya podremos ejecutarlo en nuestro cmd o en VSCode.

<br></br>
## Como instalar el buscaminas en nuestro equipo

Podeis descargar el buscaminas [a través de este link](https://github.com/AllenAsworth/3-Base-Buscaminas-Github/raw/master/ejecutable/Buscaminas.jar). Se os descargará automaticamente. Este archivo no es malicioso, aunque Google os diga que "es peligroso". Si quereis instalarlo sin necesidad de descargar programas para ello, solamente llevad el archivo a vuestro escritorio y pulsad los botones Windows+R o id a Inicio/Simbolo del sistema.

Para ejecutarlo debeis de escribir estos dos codigos nada mas y lo tendreis listo para su uso:

<b>cd Desktop</b>

<b>java -jar (nombre del archivo).jar</b>

Listo. Ya teneis disponible este Buscaminas para jugar.