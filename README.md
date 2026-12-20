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

1. Clonar el repositorio.
2. Instalar las dependencias:

   `npm install`

3. Crear un archivo `.env` en la raíz del proyecto.
4. Configurar las variables de entorno necesarias.

## Variables de entorno

El proyecto utiliza las siguientes variables:

- `PORT`: puerto del servidor.
- `NODE_ENV`: entorno de ejecución.
- `MONGO_URL`: dirección de conexión a MongoDB.
- `JWT_SECRET`: clave secreta para la autenticación.

Consultar `.env.example` para conocer las variables necesarias.

## Ejecución del servidor

Para iniciar el servidor:

`npm start`

El servidor utiliza por defecto el puerto 8080.

## Estructura del proyecto

```text
proyecto-eventos/
├── src/
│   ├── app.js
│   ├── server.js
│   ├── config/
│   ├── routes/
│   ├── controllers/
│   ├── services/
│   ├── repositories/
│   ├── dao/
│   ├── models/
│   ├── middlewares/
│   └── utils/
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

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
| GET | `/api/sessions` | Verifica la ruta inicial de sesiones. |

## Ejemplos de uso

**Verificar el servidor:**

`GET http://localhost:8080/api/health`

Respuesta:

```json
{
  "status": "ok",
  "message": "Servidor activo"
}
```

**Consultar eventos:**

`GET http://localhost:8080/api/events`

Respuesta:

```json
{
  "status": "success",
  "payload": []
}
```

## Estado del proyecto

Primera etapa: estructura inicial del backend, configuración del servidor Express, rutas, controladores y modelos base.

