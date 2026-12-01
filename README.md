
# Proyecto Final - Talento Tech

API REST desarrollada como proyecto final del curso de Back-End de Talento Tech.

El proyecto utiliza Node.js y Express para crear un servidor que permite gestionar productos y realizar operaciones de autenticación. También integra Firebase como servicio de almacenamiento y gestión de datos.

## 🚀 Tecnologías utilizadas

- Node.js
- Express.js
- JavaScript (ES Modules)
- Firebase
- JSON Web Token (JWT)
- CORS
- dotenv
- Nodemon

## 📋 Funcionalidades

- API para la gestión de productos.
- Rutas para autenticación de usuarios.
- Procesamiento de solicitudes y respuestas en formato JSON.
- Integración con Firebase.
- Manejo de errores para rutas inexistentes.
- Configuración del servidor mediante variables de entorno.

## 📁 Estructura del proyecto

```text
proyecto-final/
├── src/
│   └── routes/
│       ├── auth.routes.js
│       └── products.routes.js
├── index.js
├── package.json
├── package-lock.json
└── README.md
```

## ⚙️ Requisitos previos

Para ejecutar el proyecto es necesario tener instalado:

- [Node.js](https://nodejs.org/)
- npm, incluido con Node.js
- Git

## 🔧 Instalación

1. Clonar el repositorio:

```bash
git clone https://github.com/coroneluis97/proyecto-final.git
```

2. Ingresar a la carpeta del proyecto:

```bash
cd proyecto-final
```

3. Instalar las dependencias:

```bash
npm install
```

## 🔐 Configuración

El proyecto utiliza Firebase y variables de entorno para su configuración.

Crear un archivo `.env` en la raíz del proyecto y agregar las variables necesarias para la conexión con Firebase y los servicios de autenticación.

```env
PORT=3000
```

Completar las variables de configuración de Firebase y autenticación según los nombres utilizados en el código fuente.

**Importante:** No compartir credenciales, claves privadas ni archivos de configuración sensibles en el repositorio público.

## ▶️ Ejecución

Para iniciar el servidor:

```bash
npm start
```

Para ejecutar el proyecto en modo desarrollo:

```bash
npm run dev
```

Una vez iniciado, el servidor estará disponible en:

http://localhost:3000

## 🔗 Rutas principales

| Ruta | Descripción |
|---|---|
| `/auth` | Acceso a las rutas de autenticación. |
| `/api` | Acceso a las rutas de productos. |

Las operaciones disponibles dependen de los métodos definidos en los archivos de rutas del proyecto.

## 🌐 Demo

Podés acceder a la versión desplegada del proyecto desde el siguiente enlace:

[Ver proyecto en Vercel](https://proyecto-final-acme-f7e0.vercel.app/)

## 👨‍💻 Autor

**Luis Coronel**

Proyecto realizado para el curso de Back-End de Talento Tech.

[Ver repositorio en GitHub](https://github.com/coroneluis97/proyecto-final)
