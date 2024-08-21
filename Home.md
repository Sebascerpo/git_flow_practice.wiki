# s202414-proyecto-grupo20

Breve descripción o introducción del proyecto.

## Índice

1. [Estructura](#estructura)
2. [Ejecución](#ejecución)
3. [Uso](#uso)
4. [Pruebas](#pruebas)
5. [Otras caracteristicas](#OtrasCaracterísticas)
6. [Autor](#autor)

## Estructura

Estructura general del microservicio


	routes
	├── src # Esta carpeta contiene el código y la lógica necesarios para declarar y ejecutar la API del microservicio, así como para la comunicación con la base de datos
	│	├── main.py # Este es el archivo principal para ejecutar la API
	│	├── blueprints # Esta carpeta contiene la capa de aplicación de nuestro microservicio, responsable de declarar cada servicio API que estamos exponiendo, así como su implementación.
	│	├── commands # Esta carpeta contiene cada caso de uso que estamos implementando en nuestro microservicio, es decir, la lógica del negocio siguiendo un patrón de diseño de comandos.
	│	├── errors # Para devolver errores HTTP en los blueprints, utilizamos clases de excepción personalizadas que declaran qué mensaje y qué código HTTP retornar cuando ocurre esa excepción.
	│	├── models # Esta carpeta contiene la capa de persistencia, donde se declaran los modelos que se van a persistir en la base de datos en forma de tablas, así como la definición de cada columna.
	└── tests # Esta carpeta contiene las pruebas para los componentes principales del microservicio que han sido declarados en la carpeta /src
	├── conftest.py 
	└── blueprints # Esta carpeta contiene las pruebas de cada caso de uso que estamos implementando en nuestro microservicio.


## Ejecución

### Variables de entorno

El servidor Flask y las pruebas unitarias utilizan variables de entorno para configurar las credenciales de la base de datos y encontrar algunas configuraciones adicionales en tiempo de ejecución. Esas variables son:

```
DB_USER: Usuario de la base de datos Postgres
DB_PASSWORD: Contraseña de la base de datos Postgres
DB_HOST: Host de la base de datos Postgres
DB_PORT: Puerto de la base de datos Postgres
DB_NAME: Nombre de la base de datos Postgres
USERS_PATH: Para los microservicios que se comunican con el microservicio de Usuarios, necesitas especificar esta variable de entorno que contiene la URL utilizada para acceder a los endpoints de usuarios. (http://users:3000)
```

Estas variables de entorno deben especificarse en un archivo de nombre .env.development y un archivo de nombre .env.test y deben estar ubicados en la raíz de carpeta routes.

Como se mencionó anteriormente, tenemos dos archivos de entorno dentro de la carpeta del microservicio:

.env.template Este archivo contiene una plantilla de la estructura que el archivo .env.development utilizado por el servidor Flask requiere para funcionar.
.env.test Este es el archivo de entorno utilizado por pytest para ejecutar las pruebas unitarias.

### Despliegue del microservicio con Docker-file

Para ejecutar el microservicio localmente con Docker-file, inicialmente se debe tener configurada de forma local o con un contenedor una base de datos en Postgres 14 que coincida con los valores ingresado a las variables de entorno.

Posteriormente se debe construir la imagen ejecutando la siguiente linea, esta ejecución se debe realizar en la raíz de la carpeta users:

```bash
$> docker build . -t routes
```
Creada la imagen, ahora se debe correr el contenedor correspondiente:

```bash
$> docker run -p 3002:3002 routes
```


EXPLICACION DETALLADA MICROSERVICIO Y BASE DE DATOS

Para configuarar en docker la base de datos  se debe correr el siguiente comando para crear la base de datos, importante que 'nombre_imagen_base_de_datos' sea un nombre unico en docker, que las credenciales de postgres estén correctas, que la base de datos exista y que el puerto esté disponible

```bash
$> docker run --name (nombre_imagen_base_de_datos) -e POSTGRES_USER=(nombre_usuario) -e POSTGRES_PASSWORD=(contraseña) -e POSTGRES_DB=(nombre_base_de_datos) -p (PUERTO:PUERTO) -d postgres:13
```

Finalmente, para correr tanto base de datos y microservicio, se debe correr este comando, el cual construirá la imagen del microservicio routes y correrá la base de datos
NOTA IMPORTANTE:Correr este comando estando en la carpeta routes

```bash
$> docker build -t routes .
docker run -e DB_USER=(usuario) -e DB_PASSWORD=(contraseña) -e DB_HOST=host.docker.internal -e DB_PORT=(PUERTO) -e DB_NAME=(nombre_base_de_datos) -p 3002:3002 routes

```

## Uso

### Endpoints

### 1. Crear Trayecto

| **Campo**         | **Valor**                                                                                       |
|-------------------|-------------------------------------------------------------------------------------------------|
| **URL**           | `/routes`                                                                                      |
| **Método**        | `POST`                                                                                        |
| **Descripción**   | Crea un nuevo trayecto.                                                                        |
| **Headers**       | `Authorization: Bearer <token>`                                                                |
| **Body**          | ```json { "flightId": "string", "sourceAirportCode": "string", "sourceCountry": "string", "destinyAirportCode": "string", "destinyCountry": "string", "bagCost": "number", "plannedStartDate": "ISO 8601 string", "plannedEndDate": "ISO 8601 string" } ``` |

### 2. Obtener Trayectos

| **Campo**         | **Valor**                                                                                       |
|-------------------|-------------------------------------------------------------------------------------------------|
| **URL**           | `/routes`                                                                                      |
| **Método**        | `GET`                                                                                         |
| **Descripción**   | Obtiene una lista de trayectos.                                                                 |
| **Headers**       | `Authorization: Bearer <token>`                                                                |
| **Query Parameters** | `flight` (opcional) Filtra trayectos por ID de vuelo.                                            |
| **Respuesta**     | `200 OK` con una lista de trayectos.<br>`400 Bad Request` si hay errores en los parámetros.     |

### 3. Obtener Trayecto por ID

| **Campo**         | **Valor**                                                                                       |
|-------------------|-------------------------------------------------------------------------------------------------|
| **URL**           | `/routes/<id>`                                                                                 |
| **Método**        | `GET`                                                                                         |
| **Descripción**   | Obtiene los detalles de un trayecto por su ID.                                                  |
| **Headers**       | `Authorization: Bearer <token>`                                                                |
| **Respuesta**     | `200 OK` con los detalles del trayecto.<br>`400 Bad Request` si el ID es inválido.<br>`404 Not Found` si el trayecto no existe. |

### 4. Eliminar Trayecto

| **Campo**         | **Valor**                                                                                       |
|-------------------|-------------------------------------------------------------------------------------------------|
| **URL**           | `/routes/<id>`                                                                                 |
| **Método**        | `DELETE`                                                                                      |
| **Descripción**   | Elimina un trayecto por su ID.                                                                  |
| **Headers**       | `Authorization: Bearer <token>`                                                                |
| **Respuesta**     | `200 OK` si el trayecto fue eliminado.<br>`400 Bad Request` si el ID es inválido.<br>`404 Not Found` si el trayecto no existe. |

### 5. Verificar Estado del Servicio

| **Campo**         | **Valor**                                                                                       |
|-------------------|-------------------------------------------------------------------------------------------------|
| **URL**           | `/routes/ping`                                                                                 |
| **Método**        | `GET`                                                                                         |
| **Descripción**   | Verifica que el servicio esté funcionando.                                                     |
| **Respuesta**     | `200 OK` con el mensaje `{"message": "pong"}`.                                                  |

### 6. Resetear Base de Datos

| **Campo**         | **Valor**                                                                                       |
|-------------------|-------------------------------------------------------------------------------------------------|
| **URL**           | `/routes/reset`                                                                               |
| **Método**        | `POST`                                                                                        |
| **Descripción**   | Elimina todos los datos de la base de datos.                                                    |
| **Respuesta**     | `200 OK` si los datos fueron eliminados.<br>`500 Internal Server Error` si ocurre un error.   |


## Pruebas

Estando en la carpeta Tests de routes, correr el siguiente comando
```bash
pytest --cov-fail-under=70 --cov=src
pytest --cov-fail-under=70 --cov=src --cov-report=html
```
pytest --cov-fail-under=70 --cov=src
pytest --cov-fail-under=70 --cov=src --cov-report=html

## Otras Características (opcional)

Importante anotar que si no está levantado el microservicio de users con su respectiva base de datos (para poder obtener el token de acceso), todas las respuestas de las rutas serán
{
    "msg": "Token inválido"
}
a excepcion de los endpoints:

GET http://localhost:3002/routes/ping
POST http://localhost:3002/routes/reset

ya que no requieren token de autenticacion.

## Autor

js.cervantes@uniandes.edu.co