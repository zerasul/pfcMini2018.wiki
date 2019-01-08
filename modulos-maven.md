# Configuración de los modulos Maven

Una vez ya tenemos nuestro proyecto descargado y configurado, necesitaremos compilar todos los modulos maven que acompañan a este proyecto.

Cada módulo maven es una librería (además del proyecto principal) que nos ayudará a conectarnos a cada una de las aplicaciones. Para comprender mejor esto, vamos a mostrar aquí el fichero _Pom.xml_ principal.

 ```xml
 <?xml version="1.0" encoding="UTF-8" standalone="no"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">

	<modelVersion>4.0.0</modelVersion>
	<groupId>es.ual.vsuarez</groupId>
	<artifactId>pfcmini2018-parent</artifactId>
	<version>1.0.0-SNAPSHOT</version>
	<packaging>pom</packaging>
	<name>PfcMini 2018</name>
	<properties>
		<maven.compiler.source>1.7</maven.compiler.source>
    	<maven.compiler.target>1.7</maven.compiler.target>
	</properties>
	<modules>
		<module>ClientsConnector</module>
		<module>IotConnector</module>
		<module>ProductsConnector</module>
		<module>SalesConnector</module>
		<module>pfcmini2018</module>
	</modules>
</project>
```

Como podéis ver hay un apartado con modules y cada uno de ellos corresponde a una librería o aplicación que será construida por Maven.

Los modulos son:

*  _ClientsConnector_: Conector para obtener información para los clientes.
* _IotConnector_: Conector para conexión con el Internet de las cosas.
* _ProductsConnector_: Conector para obtener información de los productos.
* _SalesConnector_: Conector para obtener información de las ventas.
* _pfcmini2018_: Modulo para compilar y construir la aplicación maven automáticamente.

Una vez hemos visto los modulos, vamos a compilar e instalar en nuestro repositorio local las aplicaciones.

Para compilar e instalar nuestro proyecto, usaremos el siguiente comando dentro de una terminal.

**NOTA:** Recordad que tenéis que tener instalado y configurado Maven además, de tener instalada y configurada la máquina virtual java con el JDK.

```bash
mvn install
```

Tras ejecutar ese comando se iniciará la compilación y si todo va correctamente, aparecerá el siguiente mensaje:

![mvn install](images/mvninstall.png)


Una vez hecho esto ya podremos pasar a configurar y ejecutar el proyecto.