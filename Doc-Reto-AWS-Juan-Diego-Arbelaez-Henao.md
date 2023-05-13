# Documentación Reto AWS - por Juan Diego Arbelaez Henao
Reto propuesto por el equipo SysOps/Devops de la empresa XpertGroup, que consistía en la construcción de una aplicación web simple, con un paradigma serverless, la cual esta estructurada de los siguientes servicios:
- Un **Repositorio Codecommit** para el almacenamiento del código fuente del front-end construido en JavaScript y HTML, en el cual también venia integrada una funcionalidad de ArcGIS para la cargar de un mapa mundial y la georreferenciación de los datos.
- El **servicio de Amplify** para alojar, configurar y desplegar el código almacenado en Codecommit.
- El servicio de **AWS Simple Email Service** para autenticar correos electronicos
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
8. Crear una identidad en **AWS SES** de tipo correo electrónico
9. Crear una **User Pool** en en servicio de **Cognito** (la mayoría de parámetros van por default), en la sección de de Email se debe seleccionar como proveedor **AWS SES** y en la lista desplegable "desde la dirección de correo" seleccionar el correo previamente registrado en **AWS SES**. En la sección de "integrar su app" se asigna el nombre a la **User pool** y al "cliente de la aplicación inicial"
10. Actualizar el archivo de configuración en el código de la aplicación (config.js) con las ids provistas por **Cognito** (UserPoolID, UserPoolClientId) y luego cargar los cambios al repo.
11. Para verificar la funcionalidad de la nueva variación del código trataremos de registrarnos en la web, con el correo registrado inicialmente, y con uno que no lo este, en el caso del Email que habíamos suministrado en **AWS SES**, llegara un correo a esta misma dirección con un código que usaremos para verificarnos en la web, dando como resultado un mensaje de "autenticación satisfactoria" y un token que se usara en un próximo paso
12. En caso de que el usuario no este registrado emitirá un error de "Excepción no autorizado"
13. Crear una **tabla de DynamoDB** en la cual solo se configurara la partition key
14. Crar un **rol de IAM** que constara de 2 políticas: una "adjunta", cuyo nombre es **AWSLambdaBasicExecutionRole** que permite **Lambda** crear un grupo de registros en **CloudWatch** y la otra "in line" que le permitirá guardar registros en la **tabla de DynamoDB**
15. Crear una **función de Lambda**  con **Runtime node.JS 16.x, a la cual se le asignara el **Rol de IAM** previamente creado
16. Insertar dentro de la **función Lambda** el código proporcionado por el tutorial y desplegarlo
17. Probar la funcionalidad del código mediante la creación de un **evento de prueba**, guardarlo y ejecutarlo. Debe retornar un **JSON** con un código de estado 201 y en body la construcción de un registro para la **tabla de DynamoDB** 
18. Crear una **API** haciendo uso del servicio **API Getaway** de tipo ApiRest y punto de enlace final Edge optimized, que le permitira a la Api propagarse a nivel global mediante la red de **CloudFront** 
19. Crear un recurso dentro de la API.
20. Crear un **Authorizer** en la API de tipo **Cognito**, seleccionar la región y la user pool previamente creada, y la fuente del token configurada en el proyecto. Probarlo con el token generado en el inicio de sesión del paso 11 
21. Crear un método dentro del recurso de tipo **POST**, seleccionar **Lambda** para el tipo de integración y posteriormente la **Función Lambda** previamente creada. Asociar el **Authorizer** a la solicitud del metodo y crear la cabecera
22. Desplegar la API mediante un nueva etapa de implementación, esto dará como resultado la URL de nuestra API
23. Agregar la URL de nuestra API al archivo de configuración de nuestro Front-end, subir el cambio al repo
24. Actualizar la versión del ArcGIS dentro del documento en el proyecto, subir el cambio al repo
25. Probar la Funcionalidad de la app, haciendo loggin, donde nos cargara un mapa y podremos solicitar un unicornio