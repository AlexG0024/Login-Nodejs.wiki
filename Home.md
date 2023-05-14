# Welcome to the Login-Nodejs wiki!
## Descripción :
Esta API de registro de usuario te permitirá registrar nuevos usuarios en tu aplicación y almacenar su información en una base de datos MongoDB. Está construida con Node.js y utiliza Express como framework para manejar las solicitudes HTTP. También utiliza el módulo Mongoose para conectarse a la base de datos y realizar operaciones de CRUD (crear, leer, actualizar y eliminar) en los datos de usuario.

La API tiene una función de registro de usuario que permite a los usuarios registrarse con una dirección de correo electrónico y una contraseña. La contraseña se almacena de forma segura en la base de datos con el algoritmo de cifrado bcrypt. También hay una función de inicio de sesión que permite a los usuarios iniciar sesión en su cuenta.

La API cuenta con una sólida validación de entrada para garantizar que los datos ingresados por los usuarios sean válidos y seguros. Utiliza el módulo Validator de npm para verificar que la dirección de correo electrónico sea válida y que la contraseña cumpla con ciertos requisitos de seguridad.
## Tecnologías utilizadas
* Node.js
* Express
* MongoDB
* Mongoose
* mongoose-pagination
* Bcrypt
* Validator
* multer
* moment 
* jwt-simple 
* cors 

## Características
* Registro de usuario
* Inicio de sesión de usuario
* Almacenamiento seguro de contraseñas
* Validación de entrada de usuario
* Operaciones de CRUD en los datos de usuario

## Instalación
Para instalar la API en tu proyecto, sigue estos pasos:

1. Clona el repositorio en tu máquina local.
1. Instala las dependencias con el comando npm install.
1. Crea un archivo .env y agrega las variables de entorno necesarias 
* PORT // Puerto 
* MONGO_URL // URL de la base de dato 
1. Ejecuta la API con el comando npm start.

## # Uso
Para usar la API en tu aplicación, envía solicitudes HTTP a las rutas correspondientes. Aquí hay algunas de las rutas disponibles:

POST /api/register: Registra un nuevo usuario.
POST /api/login: Inicia sesión en una cuenta de usuario existente.

## Comandos de inicio
* npm init
* npm install express
* npm install mongoose
* npm install mongoose-pagination
* npm install multer
* npm install moment
* npm install validator
* npm install bcrypt
* npm install jwt-simple
* npm install cors
* npm install nodemon --save-devss
* npm instalar dotenv
* npm i dotenv
