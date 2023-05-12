# Documentación Reto AWS - por Juan Diego Arbelaez Henao
Reto propuesto por el equipo SysOps/Devops de la empresa XpertGroup, que consistía en la construcción de una aplicación web simple, con un paradigma serverless, la cual esta estructurada de los siguientes servicios:
- Un **Repositorio Codecommit** para el almacenamiento del código fuente del front-end construido en JavaScript y HTML, en el cual también venia integrada una funcionalidad de ArcGIS para la cargar de un mapa mundial y la georreferenciación de los datos.
- El **servicio de Amplify** para alojar, configurar y desplegar el código almacenado en Codecommit.
- El **servicio de Cognito** para las funciones de registro, autenticación e inicio de sesión de los usuarios en la App.
- Una **Tabla de DynamoDB** que se encargara del almacenamiento de los registros producto de las integraciones dentro de la App.
- Una **funcion lambda** con un identificador de RunTime nodeJs16.x que permitirá la creación de registros en la tabla de DynamoBD.
- Una **API Getaway** que unirá las funcionalidades del front-end (sitio alojado en amplify), el back-end (funcion Lamda) y la capa de seguridad de usuarios (user pool Cognito).

Producto de la conjunción de los componentes previamente descritos se hizo el despliegue de la aplicación **"WildRydes"** cuyas funcionalidades comprenden una **pagina de inicio** con información general de la APP, **pagina de registro** de usuarios, **loggin con autenticación** para los mismos, y finalmente como parte principal de la lógica de negocio el servicio de **solicitar un pony**, que serviría como una solicitud al server, con el nombre de un pony con sus respectivas características, longitud y latitud de la petición.

Para ensamblar la mini app **"WildRydes"** se siguieron los siguientes pasos:
1. Crear un repositorio en **codeComite**
2. Crear un juego de credenciales para acceder al **codecommit** por el metodo HTTP
3. Clonar y llenar el repositorio haciendo uso de los recursos proveídos por el tutorial (Código JS y HTML)
4. Crear una nueva aplicación en **Amplify** en modo **web host app**, se usara el repo de **codeCommit** como fuente, en la rama master (default), seleccionando la opción de "permitir la copia de todos los archivos de raíz"
5. Guardar e implementar
6. Luego de esperar el despliegue, **Amplify** nos dará un link que nos permitirá visualizar la web desplegada
7. Como parte de la comprensión de las funcionalidades de **Amplify** el tutorial nos pide modificar el titulo de la web, cargar cambios al repo y verlos reflejados automáticamente en la pagina
8. crear una **User Pool** en en servicio de **Cognito** 


