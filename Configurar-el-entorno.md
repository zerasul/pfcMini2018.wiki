# Configurar el Entorno de Desarrollo

En este apartado vamos a ver como Instalar y configurar todas las herramientas que necesitaremos para ejecutar este proyecto.

Comenzaremos por el entorno de Desarrollo para Mule ESB de _Anypoint Studio_ y la máquina virtual Java, seguido de la configuración de _Apache Maven_ y por último la herramienta SoapUI para poder probar posteriormente nuestros proyectos.

## Máquina Virtual Java

En primer lugar, es necesario tener instaladas las herramientas de desarrollo para la máquina virtual Java (JDK) de forma que tengamos instalado y cofigurado nuestro sistema para poder tener todas las herramientas que nos permite.

Primero; descargamos las herramientas de su [página Oficial de Oracle](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

**NOTA:** En este proyecto se ha utilizado la implementación de oracle pero es válido utilizar otras implementaciones como OpenJDK.

Una vez descargado e instalado, necesitamos comprobar que el PATH de nuestro sistema esta correctamente configurado y que apunta al JDK en vez de utilizar un JRE para ejecutar nuestros proyectos.

Si requiere configuración adicional, puede comprobar el siguiente [enlace](https://www.aprenderaprogramar.com/index.php?option=com_content&view=article&id=389:configurar-java-en-windows-variables-de-entorno-javahome-y-path-cu00610b&catid=68&Itemid=188).

## Anypoint Studio

Una vez que se ha instalado y configurado el JDK de java, ya podremos usar Anypoint Studio para que tenga todas las herramientas disponibles.

En primer lugar, nos descargaremos [Anypoint Studio](https://www.mulesoft.com/platform/studio) de su página oficial; es posible que nos pida una serie de datos; esto dependerá de la versión que descarguemos,etc...

Para este proyecto se requiere Anypoint Studio 6.0 o superior, con Mule Runtime 3.9 instalado.

Una vez descargado, solo necesitaremos descomprimirlo ( O si es en un MacOs, solo se requiere copiar la App a la carpeta de aplicaciones).

Si al arrancar la aplicación; os dice que no encuentra el JDK, deberéis revisar que tenéis configurada la máquina virtual java correctamente.

## Apache maven

Apache maven, es un gestor de configuración y construcción que permite a proyectos Java, poder configurar su configuración y construcción, no solo sus dependencias, sino también la configuración de la construcción.

Para instalar Maven, nos lo descargaremos de la página oficial de [Apache Maven](https://maven.apache.org/download.cgi).

Una vez descargado, vamos a descomprimir el fichero donde más nos guste. Con esto ya tendremos acceso a Apache Maven; sin embargo, tenemos que configurar Anypoint Studio para que utilice este gestor.

Para ello, abriremos Anypoint Studio y seleccionaremos el menú _Windows->Preferences..._ o en Mac _Anypoint Studio->Preferences..._.

En esta pantalla donde podremos configurar el entorno, buscaremos la opción Maven.

![anypointmaven](images/preferencesmaven.png)

En ella, veremos que hay una opción que nos pide la ruta de instalación del home de Maven; pulsaremos el botón browse y seleccioanaremos la ruta de maven.

Pulsaremos OK y ya podremos utilizar maven con Anypoint Studio.

Sin embargo, para tener todas las funcionalidades del proyecto, necesitaremos configurar Maven para poder utilizarlo desde la consola de comandos; por lo que necesitaremos configurar Maven en nuestro PATH.

En el siguiente [enlace](https://maven.apache.org/install.html) podéis encontrar como hacerlo.