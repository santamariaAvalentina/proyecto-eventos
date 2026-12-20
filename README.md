# Mi Gran Evento

## Descripción del proyecto

Mi Gran Evento es una plataforma digital para la creación y gestión de eventos sociales, principalmente casamientos y fiestas de 15 años.

El objetivo es permitir que los organizadores puedan crear sus eventos, administrar sus invitados y gestionar las confirmaciones de asistencia.

Este proyecto se desarrolla como trabajo final del curso Programación Backend II de Coderhouse.

## Temática

Invitaciones digitales y gestión de invitados para eventos sociales.

## Tecnologías utilizadas

- Node.js
- Express
- MongoDB
- Mongoose
- JavaScript (ES Modules)
- dotenv

## Instalación

1. Clonar el repositorio:

   `git clone https://github.com/santamariaAvalentina/proyecto-eventos.git`

2. Ingresar a la carpeta del proyecto:

   `cd proyecto-eventos`

3. Instalar las dependencias:

   `npm install`

4. Crear un archivo `.env` en la raíz del proyecto.

5. Configurar las variables de entorno tomando como referencia el archivo `.env.example`.

## Variables de entorno

El proyecto utiliza las siguientes variables:

- `PORT`: puerto en el que se ejecuta el servidor.
- `NODE_ENV`: entorno de ejecución.
- `MONGO_URL`: dirección de conexión a MongoDB.
- `JWT_SECRET`: clave secreta que se utilizará para la autenticación.

Consultar el archivo `.env.example` para conocer las variables necesarias.

## Ejecución del servidor

Para iniciar el servidor:

`npm start`

Para ejecutar el servidor en modo desarrollo, con reinicio automático al detectar cambios:

`npm run dev`

El servidor utiliza por defecto el puerto 8080.

## Estructura del proyecto

```text
proyecto-eventos/
├── src/
│   ├── app.js
│   ├── server.js
│   ├── config/
│   │   └── .gitkeep
│   ├── routes/
│   │   ├── health.router.js
│   │   ├── events.router.js
│   │   └── sessions.router.js
│   ├── controllers/
│   │   ├── health.controller.js
│   │   ├── events.controller.js
│   │   └── sessions.controller.js
│   ├── services/
│   │   └── .gitkeep
│   ├── repositories/
│   │   └── .gitkeep
│   ├── dao/
│   │   └── .gitkeep
│   ├── models/
│   │   ├── User.js
│   │   └── Event.js
│   ├── middlewares/
│   │   └── .gitkeep
│   └── utils/
│       └── .gitkeep
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Arquitectura

El proyecto utiliza una arquitectura organizada por capas para separar responsabilidades y facilitar el mantenimiento y crecimiento de la aplicación.

- **Config:** contiene la configuración general del proyecto.
- **Routes:** define las rutas y endpoints de la API.
- **Controllers:** gestiona las solicitudes y respuestas HTTP.
- **Services:** contiene la lógica de negocio.
- **Repositories:** se encarga de la comunicación con la capa de datos.
- **DAO:** organiza el acceso a los datos.
- **Models:** define los esquemas de datos mediante Mongoose.
- **Middlewares:** contiene funciones intermedias para el procesamiento de solicitudes.
- **Utils:** contiene funciones auxiliares reutilizables.

## Roles del sistema

Se proyectan los siguientes roles:

- **Administrador:** administra la plataforma.
- **Organizador:** crea y gestiona sus propios eventos e invitados.
- **Invitado:** recibe invitaciones y confirma su asistencia.

La implementación de autenticación y autorización se incorporará en futuras etapas del proyecto.

## Endpoints disponibles

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/health` | Verifica el estado del servidor. |
| GET | `/api/events` | Obtiene el listado de eventos. |
| GET | `/api/sessions` | Accede a la ruta inicial de sesiones. |

## Ejemplos de uso

### Verificar el servidor

Solicitud:

`GET http://localhost:8080/api/health`

Respuesta:

```json
{
  "status": "ok",
  "message": "Servidor activo"
}
```

### Consultar eventos

Solicitud:

`GET http://localhost:8080/api/events`

Respuesta:

```json
{
  "status": "success",
  "payload": []
}
```

## Estado del proyecto

Primera etapa: estructura inicial del backend, configuración del servidor Express, organización por capas, definición de rutas, controladores y modelos base.

Las funcionalidades de registro, autenticación, autorización y gestión completa de eventos se incorporarán en las próximas etapas del desarrollo.