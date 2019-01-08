# Configurar y ejecutar el proyecto

Tras tener ya todo el proyecto compilado, ya podremos pasar a ejecutar nuestro proyecto. 

Como hemos mencionado antes, puede que tengamos algunos errores de compilación en Anyoint studio; esto es debido a que no estaban instaladas las librerías.

Al compilar e instalar con Maven ya estarán disponibles y se podrán utilizar desde Anypoint Studio; esto se podrá hacer; pulsando el botón derecho en nuestro proyecto y pulsando la opción; _Mule->Update project's dependencies_.

Una vez actualizadas las dependencias los errores deberían de eliminarse.

Tras tener nuestro proyecto compilado, ya podremos ejecutarlo; para ello haremos click derecho en nuestro proyecto y pulsaremos la opción _Run as...->Mule application with maven_.

Tras una configuración y ejecución del proyecto, debería de aparecer en la consola el siguiente mensaje:

![console](images/console.png)

Ahora ya podemos obtener el documento WSDL accediendo a la dirección:

```bash
http://localhost:8081/myservice?wsdl
```

## Prueba con SOAPUI

Tras tener la aplicación en ejecución ya podemos realizar una prueba a través de SOAPUI; para ello, ejecutaremos SOAPUI, y crearemos un nuevo proyecto SOAP.

Esto nos permitirá poner la dirección del documento WSDL y tras pegar la dirección anterior, podremos ejecutar las distintas operaciones que nos provee este servicio.

![soapui](images/soapui.png)