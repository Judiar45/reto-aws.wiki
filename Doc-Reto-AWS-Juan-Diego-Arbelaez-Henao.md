Documentación Reto AWS - por Juan Diego Arbelaez Henao
Reto propuesto por el equipo SysOps/Devops de la empresa XpertGroup, que consistía en la construcción de una aplicación web simple, con un paradigma serverless, la cual es estructurada de los siguientes servicios:
- _**Repositorio Codecommit**_ para el almacenamiento del código fuente del front-end construido en JavaScript y HTML, en el cual también venia integrada una funcionalidad de ArcGIS para la Georreferenciación de los datos.
- El **servicio de Amplify** para alojar, configurar y desplegar el código almacenado en Codecommit.
- El **servicio de Cognito** para las funciones de registro, autenticación e inicio de sesión de los usuarios en la App.
- Una **Tabla de DynamoDB** que se encargara del almacenamiento de los registros producto de las integraciones dentro de la App.
- Una **funcion lambda** con un identificador de RunTime nodeJs16.x que permitirá la creación de registros en la tabla de DynamoBD.
- Una **API Getaway** que unirá las funcionalidades del front-end (sitio alojado en amplify), el back-end (funcion Lamda) y la capa de seguridad de usuarios (user pool Cognito).



