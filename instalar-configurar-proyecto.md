Una vez que tenemos el entorno configurado, vamos a proceder a descargar y configurar el proyecto tanto Mule como las librerías Java.

En primer lugar, nos descargaremos el proyecto ya sea utilizando git, o descargando el zip desde la web de Github. En caso de usar Git, sería el siguiente comando.

```bash
git clone https://github.com/zerasul/pfcMini2018.git
```

Una vez hecho esto veremos que se compone de una serie de carpetas junto con un fichero llamado _pom.xml_ es importante conservar este fichero ya que nos ayudará a la hora de compilar nuestro proyecto.

Ahora, vamos a importar el proyecto _Mule_ a nuestro entorno Anypoint; en este caso, solo importaremos el proyecto Mule, el resto lo compilaremos e instalaremos usando Maven.

Para importar el proyecto desde _Anypoint_ usaremos el menú File->import...

En esta pantalla, buscaremos la opción de importar un proyecto Maven (_Maven based mule project_), y pulsaremos siguiente.

![import maven](imagenes/importarmaven.png)