# Endpoints API

## Códigos de Respuesta Comunes

- **200** - OK
- **400** - Solicitud Incorrecta
- **401** - No Autorizado
- **404** - No Encontrado
- **429** - Demasiadas Solicitudes
- **500** - Error Interno del Servidor

## Endpoints de Actividad (Activity)

### Obtener Todas las Actividades
- **Endpoint:** `GET /Activity`
- **Descripción:** Obtiene todas las actividades
- **Autenticación:** Requerida
- **Respuesta:** Lista de actividades con:
  ```json
  {
    "idActivity": número,
    "nameActivity": texto,
    "urlIcon": texto
  }
  ```

### Crear Actividad
- **Endpoint:** `POST /Activity`
- **Descripción:** Crea una nueva actividad
- **Autenticación:** Requerida
- **Cuerpo de la Solicitud:**
  ```json
  {
    "nameActivity": texto,
    "urlIcon": texto
  }
  ```

### Obtener Actividad por ID
- **Endpoint:** `GET /Activity/{id}`
- **Descripción:** Obtiene una actividad específica
- **Autenticación:** Requerida
- **Parámetros:** `id` (parámetro de ruta)
- **Respuesta:** Detalles de la actividad con la misma estructura que Obtener Todas

### Actualizar Actividad
- **Endpoint:** `PUT /Activity/{id}`
- **Descripción:** Actualiza una actividad existente
- **Autenticación:** Requerida
- **Parámetros:** `id` (parámetro de ruta)
- **Cuerpo de la Solicitud:** Igual que Crear Actividad

### Eliminar Actividad
- **Endpoint:** `DELETE /Activity/{id}`
- **Descripción:** Elimina una actividad
- **Autenticación:** Requerida
- **Parámetros:** `id` (parámetro de ruta)

## Endpoints de Autenticación (Auth)

### Registro
- **Endpoint:** `POST /Auth/register`
- **Descripción:** Registra un nuevo usuario
- **Cuerpo de la Solicitud:**
  ```json
  {
    "email": texto,
    "password": texto,
    "nameUser": texto,
    "captchaToken": texto
  }
  ```

### Inicio de Sesión
- **Endpoint:** `POST /Auth/login`
- **Descripción:** Autentica un usuario
- **Cuerpo de la Solicitud:**
  ```json
  {
    "email": texto,
    "password": texto,
    "rememberMe": booleano,
    "captchaToken": texto
  }
  ```
- **Respuesta:**
  ```json
  {
    "nameUser": texto,
    "userId": número,
    "email": texto,
    "role": texto,
    "profilePicture": texto
  }
  ```

### Verificar Sesión
- **Endpoint:** `GET /Auth/check-session`
- **Descripción:** Valida la sesión actual
- **Autenticación:** Requerida
- **Respuesta:** Igual que la respuesta de inicio de sesión

### Obtener Perfil
- **Endpoint:** `GET /Auth/profile`
- **Descripción:** Obtiene información del perfil del usuario
- **Autenticación:** Requerida
- **Respuesta:**
  ```json
  {
    "userName": texto,
    "email": texto,
    "phoneNumber": texto,
    "profilePicture": texto,
    "emailNotification": booleano,
    "emailPost": booleano
  }
  ```

### Actualizar Perfil
- **Endpoint:** `PUT /Auth/update-profile`
- **Descripción:** Actualiza el perfil del usuario
- **Autenticación:** Requerida
- **Cuerpo de la Solicitud:**
  ```json
  {
    "nameUser": texto,
    "telephone": texto,
    "email": texto,
    "stateId": número,
    "accountDeleted": booleano,
    "emailNotification": booleano,
    "emailPost": booleano,
    "picture": texto
  }
  ```

### Eliminar Perfil
- **Endpoint:** `DELETE /Auth/delete-profile`
- **Descripción:** Elimina el perfil del usuario
- **Autenticación:** Requerida

### Actualizar Contraseña
- **Endpoint:** `POST /Auth/update-password`
- **Descripción:** Actualiza la contraseña del usuario
- **Autenticación:** Requerida
- **Cuerpo de la Solicitud:**
  ```json
  {
    "currentPassword": texto,
    "newPassword": texto
  }
  ```

### Solicitar Restablecimiento de Contraseña
- **Endpoint:** `POST /Auth/request-reset-password`
- **Descripción:** Solicita restablecer la contraseña
- **Cuerpo de la Solicitud:**
  ```json
  {
    "email": texto
  }
  ```

### Verificar Restablecimiento de Contraseña
- **Endpoint:** `POST /Auth/verify-reset-password`
- **Descripción:** Verifica y completa el restablecimiento de contraseña
- **Cuerpo de la Solicitud:**
  ```json
  {
    "email": texto,
    "newPassword": texto,
    "token": texto
  }
  ```

### Cerrar Sesión
- **Endpoint:** `POST /Auth/logout`
- **Descripción:** Cierra la sesión del usuario actual
- **Autenticación:** Requerida

### Obtener Clave Pública
- **Endpoint:** `GET /Auth/public-key`
- **Descripción:** Obtiene la clave pública para encriptación

### Encriptar Contraseña
- **Endpoint:** `POST /Auth/encrypt-password`
- **Descripción:** Encripta una contraseña unicamente desde el backend
- **Cuerpo de la Solicitud:**
  ```json
  {
    "password": texto
  }
  ```

## Endpoints de Ciudad (City)

### Obtener Todas las Ciudades
- **Endpoint:** `GET /City`
- **Descripción:** Obtiene todas las ciudades
- **Autenticación:** Requerida
- **Respuesta:** Lista de ciudades con:
  ```json
  {
    "idCity": número,
    "nameCity": texto,
    "idDepartment": número,
    "departmentCity": texto
  }
  ```

### Crear Ciudad
- **Endpoint:** `POST /City`
- **Descripción:** Crea una nueva ciudad
- **Autenticación:** Requerida
- **Cuerpo de la Solicitud:**
  ```json
  {
    "nameCity": texto,
    "idDepartment": número
  }
  ```

### Obtener Ciudad por ID
- **Endpoint:** `GET /City/{id}`
- **Descripción:** Obtiene una ciudad específica
- **Autenticación:** Requerida
- **Parámetros:** `id` (parámetro de ruta)
- **Respuesta:** Detalles de la ciudad con la misma estructura que Obtener Todas

### Actualizar Ciudad
- **Endpoint:** `PUT /City/{id}`
- **Descripción:** Actualiza una ciudad existente
- **Autenticación:** Requerida
- **Parámetros:** `id` (parámetro de ruta)
- **Cuerpo de la Solicitud:** Igual que Crear Ciudad

### Eliminar Ciudad
- **Endpoint:** `DELETE /City/{id}`
- **Descripción:** Elimina una ciudad
- **Autenticación:** Requerida
- **Parámetros:** `id` (parámetro de ruta)

## Endpoints de Departamento (Department)

### Obtener Todos los Departamentos
- **Endpoint:** `GET /Department`
- **Descripción:** Obtiene todos los departamentos
- **Autenticación:** Requerida
- **Respuesta:** Lista de departamentos con:
  ```json
  {
    "idDepartment": número,
    "nameDepartment": texto
  }
  ```

### Crear Departamento
- **Endpoint:** `POST /Department`
- **Descripción:** Crea un nuevo departamento
- **Autenticación:** Requerida
- **Cuerpo de la Solicitud:**
  ```json
  {
    "nameDepartment": texto
  }
  ```

### Obtener Departamento por ID
- **Endpoint:** `GET /Department/{id}`
- **Descripción:** Obtiene un departamento específico
- **Autenticación:** Requerida
- **Parámetros:** `id` (parámetro de ruta)
- **Respuesta:** Detalles del departamento con la misma estructura que Obtener Todos

### Actualizar Departamento
- **Endpoint:** `PUT /Department/{id}`
- **Descripción:** Actualiza un departamento existente
- **Autenticación:** Requerida
- **Parámetros:** `id` (parámetro de ruta)
- **Cuerpo de la Solicitud:** Igual que Crear Departamento

### Eliminar Departamento
- **Endpoint:** `DELETE /Department/{id}`
- **Descripción:** Elimina un departamento
- **Autenticación:** Requerida
- **Parámetros:** `id` (parámetro de ruta)

## Endpoints del Mapa (Map)

### Obtener Puntos del Mapa
- **Endpoint:** `GET /Map/Points`
- **Descripción:** Obtiene todos los puntos del mapa
- **Respuesta:** Lista de puntos con:
  ```json
  {
    "idPlace": número,
    "namePlace": texto,
    "description": texto,
    "address": texto,
    "link": texto,
    "latitude": número,
    "longitude": número,
    "rating": número
  }
  ```

### Obtener Detalles de Lugar
- **Endpoint:** `GET /Map/Place/{id}`
- **Descripción:** Obtiene información detallada sobre un lugar
- **Parámetros:** `id` (parámetro de ruta)
- **Respuesta:** Información detallada del lugar incluyendo ubicación, reseñas, imágenes y actividades

### Obtener Reseñas de Lugar
- **Endpoint:** `GET /Map/Reviews/{id}`
- **Descripción:** Obtiene reseñas de un lugar específico
- **Parámetros:** `id` (parámetro de ruta)
- **Respuesta:** Lista de reseñas con:
  ```json
  {
    "idReview": número,
    "rate": número,
    "comment": texto,
    "dateCreated": texto,
    "dateModified": texto,
    "personName": texto
  }
  ```

## Endpoints de Lugar (Place)

### Obtener Carrusel de Inicio
- **Endpoint:** `GET /Place/GetStartCarrousel`
- **Descripción:** Obtiene elementos del carrusel
- **Respuesta:** Lista de elementos con:
  ```json
  {
    "name": texto,
    "rating": número,
    "url": texto
  }
  ```

### Obtener Lista de Actividades
- **Endpoint:** `GET /Place/GetListActivities`
- **Descripción:** Obtiene lugares con actividades

### Buscar Lugares
- **Endpoint:** `POST /Place/Search`
- **Descripción:** Busca lugares
- **Cuerpo de la Solicitud:**
  ```json
  {
    "search": texto
  }
  ```

### Obtener Lugar Aleatorio
- **Endpoint:** `GET /Place/Random`
- **Descripción:** Obtiene un lugar aleatorio

### Operaciones CRUD
- **GET /Place** - Listar todos los lugares
- **POST /Place** - Crear nuevo lugar
- **GET /Place/{id}** - Obtener lugar específico
- **PUT /Place/{id}** - Actualizar lugar
- **DELETE /Place/{id}** - Eliminar lugar

## Endpoints de Reseñas (Review)

### Obtener Todas las Reseñas
- **Endpoint:** `GET /Review`
- **Descripción:** Obtiene todas las reseñas
- **Autenticación:** Requerida

### Crear Reseña
- **Endpoint:** `POST /Review`
- **Descripción:** Crea una nueva reseña
- **Autenticación:** Requerida
- **Cuerpo de la Solicitud:**
  ```json
  {
    "rate": número,
    "comment": texto,
    "personId": número,
    "placeId": número
  }
  ```

### Operaciones CRUD
- **GET /Review/{id}** - Obtener reseña específica
- **PUT /Review/{id}** - Actualizar reseña
- **DELETE /Review/{id}** - Eliminar reseña

### Eliminar Reseña por Administrador
- **Endpoint:** `DELETE /ReviewByAdmin/{id}`
- **Descripción:** Permite al administrador eliminar una reseña con motivo
- **Autenticación:** Requerida (Admin)
- **Cuerpo de la Solicitud:**
  ```json
  {
    "comment": texto,
    "reason": texto,
    "personEmail": texto
  }
  ```

## Endpoint de Estado (Status)

### Obtener Estado
- **Endpoint:** `GET /Status`
- **Descripción:** Obtiene el estado de la API
- **Respuesta:**
  ```json
  {
    "status": texto,
    "version": texto,
    "uptime": texto,
    "databaseConnection": booleano,
    "timestamp": texto
  }
  ```