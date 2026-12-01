# API de Películas - Proyecto Final Back-End Node.js

API REST construida con Node.js, Express 5 y Firebase Firestore para gestionar un catálogo de películas, con autenticación basada en JWT para las operaciones de escritura.

## Requisitos previos

- [Node.js](https://nodejs.org/) (v18 o superior recomendado)
- Una cuenta y proyecto en [Firebase](https://firebase.google.com/) con **Cloud Firestore** habilitado

## Instalación y configuración

1. **Instalar dependencias:**

   ```bash
   npm install
   ```

2. **Configurar las variables de entorno:**

   Copia el archivo `.env.example` y renombralo a `.env` en la raíz del proyecto:

   ```bash
   cp .env.example .env
   ```

   > En Windows PowerShell podés usar `Copy-Item .env.example .env`.

   Completa el archivo `.env` con tus propios valores:

   ```env
   PORT=3000

   FIREBASE_API_KEY=tu_api_key
   FIREBASE_AUTH_DOMAIN=tu_proyecto.firebaseapp.com
   FIREBASE_PROJECT_ID=tu_project_id
   FIREBASE_STORAGE_BUCKET=tu_proyecto.appspot.com
   FIREBASE_MESSAGING_SENDER_ID=tu_sender_id
   FIREBASE_APP_ID=tu_app_id

   DEMO_EMAIL=admin@ejemplo.com
   DEMO_PASSWORD=tu_password_seguro
   JWT_SECRET=tu_clave_secreta_jwt
   ```

   - `FIREBASE_*`: credenciales de tu aplicación web en Firebase (Configuración del proyecto -> Tus apps).
   - `DEMO_EMAIL` y `DEMO_PASSWORD`: credenciales que se validarán en el endpoint de login.
   - `JWT_SECRET`: clave secreta utilizada para firmar y verificar los tokens JWT.

3. **Ejecutar el proyecto:**

   - Modo desarrollo (con recarga automática):

     ```bash
     npm run dev
     ```

   - Modo producción:

     ```bash
     npm start
     ```

   El servidor quedará escuchando en `http://localhost:3000`. Podés verificar que está activo haciendo un `GET` a `http://localhost:3000/`, que responderá:

   ```json
   {
     "message": "API funcionando correctamente"
   }
   ```

## Endpoints disponibles

| Método | Ruta | Autenticación | Descripción |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Pública | Verifica que la API esté funcionando |
| `POST` | `/api/auth/login` | Pública | Inicia sesión y devuelve un token JWT |
| `GET` | `/api/movies` | Pública | Lista todas las películas |
| `GET` | `/api/movies/:id` | Pública | Obtiene una película por su ID |
| `POST` | `/api/movies` | JWT (`Bearer`) | Crea una nueva película |
| `DELETE` | `/api/movies/:id` | JWT (`Bearer`) | Elimina una película por su ID |

## Cómo probar en Postman (Login y ruta protegida)

### 1. Iniciar sesión para obtener el token

1. Crea una nueva petición en Postman con método **`POST`** a:
   ```
   http://localhost:3000/api/auth/login
   ```
2. En la pestaña **Body**, selecciona **raw** y formato **JSON**.
3. Ingresa las credenciales configuradas en `DEMO_EMAIL` y `DEMO_PASSWORD` dentro de tu `.env`:
   ```json
   {
     "email": "admin@ejemplo.com",
     "password": "tu_password_seguro"
   }
   ```
4. Haz clic en **Send**.
   - **Respuesta exitosa (`200 OK`):**
     ```json
     {
       "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
     }
     ```
   - Si falta `email` o `password`, devolverá **`400 Bad Request`**.
   - Si las credenciales no coinciden, devolverá **`401 Unauthorized`**.

### 2. Probar una ruta protegida (`POST /api/movies`)

1. Copia el valor de `token` obtenido en el paso anterior.
2. Crea una nueva petición en Postman con método **`POST`** a:
   ```
   http://localhost:3000/api/movies
   ```
3. Ve a la pestaña **Authorization**, selecciona **Auth Type: Bearer Token** y pega el token en el campo **Token**.
   *(Alternativamente, en **Headers** agrega `Authorization` con valor `Bearer <tu_token>`).*
4. Ve a la pestaña **Body**, selecciona **raw** y formato **JSON**, e ingresa los datos de la película (`title` y `year` son obligatorios):
   ```json
   {
     "title": "Matrix",
     "year": 1999
   }
   ```
5. Haz clic en **Send**.
   - **Respuesta exitosa (`201 Created`):** devuelve la película creada con su `id` generado en Firestore.
   - Si no envías el token, devolverá **`401 Unauthorized`**.
   - Si el token es inválido o expiró (dura 1 hora), devolverá **`403 Forbidden`**.
   - Para eliminar esa película luego, podés hacer **`DELETE http://localhost:3000/api/movies/<id>`** usando el mismo **Bearer Token**.
