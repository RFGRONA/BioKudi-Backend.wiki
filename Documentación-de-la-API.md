# Endpoints API

## API de Biokudi

### `/Activity`

#### `GET /Activity`
Obtiene una lista de actividades.

- **Método**: `GET`
- **Descripción**: Recupera una lista de todas las actividades disponibles.
- **Respuesta Exitosa** (`200`):
    ```json
    [
      {
        "idActivity": 1,
        "nameActivity": "Yoga",
        "urlIcon": "http://example.com/yoga.png"
      }
    ]
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `POST /Activity`
Crea una nueva actividad.

- **Método**: `POST`
- **Descripción**: Crea una nueva actividad en el sistema.
- **Cuerpo de la Solicitud**:
    ```json
    {
      "nameActivity": "Meditación",
      "urlIcon": "http://example.com/meditacion.png"
    }
    ```
- **Respuesta Exitosa** (`200`): La actividad fue creada exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `GET /Activity/{id}`
Obtiene los detalles de una actividad específica.

- **Método**: `GET`
- **Parámetro**: `id` (int, requerido)
- **Respuesta Exitosa** (`200`):
    ```json
    {
      "idActivity": 1,
      "nameActivity": "Yoga",
      "urlIcon": "http://example.com/yoga.png"
    }
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `PUT /Activity/{id}`
Actualiza una actividad específica.

- **Método**: `PUT`
- **Parámetro**: `id` (int, requerido)
- **Cuerpo de la Solicitud**:
    ```json
    {
      "nameActivity": "Yoga Avanzado",
      "urlIcon": "http://example.com/yoga_avanzado.png"
    }
    ```
- **Respuesta Exitosa** (`200`): La actividad fue actualizada correctamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `DELETE /Activity/{id}`
Elimina una actividad.

- **Método**: `DELETE`
- **Parámetro**: `id` (int, requerido)
- **Respuesta Exitosa** (`200`): La actividad fue eliminada exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

---

### `/Auth`

#### `POST /Auth/register`
Registra un nuevo usuario.

- **Método**: `POST`
- **Cuerpo de la Solicitud**:
    ```json
    {
      "email": "user@example.com",
      "password": "password123",
      "nameUser": "Juan Pérez",
      "captchaToken": "abc123"
    }
    ```
- **Respuesta Exitosa** (`200`): Registro exitoso.
- **Códigos de error**: `400`, `404`, `429`, `500`

#### `POST /Auth/login`
Autentica a un usuario.

- **Método**: `POST`
- **Cuerpo de la Solicitud**:
    ```json
    {
      "email": "user@example.com",
      "password": "password123",
      "rememberMe": true,
      "captchaToken": "abc123"
    }
    ```
- **Respuesta Exitosa** (`200`):
    ```json
    {
      "nameUser": "Juan Pérez",
      "userId": 1,
      "email": "user@example.com",
      "role": "admin",
      "profilePicture": "http://example.com/profile.jpg"
    }
    ```
- **Códigos de error**: `400`, `404`, `429`, `500`

#### `GET /Auth/check-session`
Verifica la sesión del usuario autenticado.

- **Método**: `GET`
- **Respuesta Exitosa** (`200`):
    ```json
    {
      "nameUser": "Juan Pérez",
      "userId": 1,
      "email": "user@example.com",
      "role": "admin",
      "profilePicture": "http://example.com/profile.jpg"
    }
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `GET /Auth/profile`
Obtiene el perfil del usuario autenticado.

- **Método**: `GET`
- **Respuesta Exitosa** (`200`):
    ```json
    {
      "userName": "Juan Pérez",
      "email": "user@example.com",
      "phoneNumber": "1234567890",
      "profilePicture": "http://example.com/profile.jpg",
      "emailNotification": true,
      "emailPost": false
    }
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `PUT /Auth/update-profile`
Actualiza el perfil del usuario autenticado.

- **Método**: `PUT`
- **Cuerpo de la Solicitud**:
    ```json
    {
      "nameUser": "Juan Pérez",
      "telephone": "1234567890",
      "email": "user@example.com",
      "stateId": 1,
      "accountDeleted": false,
      "emailNotification": true,
      "emailPost": true,
      "picture": "http://example.com/profile_updated.jpg"
    }
    ```
- **Respuesta Exitosa** (`200`): Perfil actualizado.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `DELETE /Auth/delete-profile`
Elimina el perfil del usuario autenticado.

- **Método**: `DELETE`
- **Respuesta Exitosa** (`200`): Perfil eliminado.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `POST /Auth/update-password`
Actualiza la contraseña del usuario.

- **Método**: `POST`
- **Cuerpo de la Solicitud**:
    ```json
    {
      "currentPassword": "old_password",
      "newPassword": "new_password"
    }
    ```
- **Respuesta Exitosa** (`200`): Contraseña actualizada.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `POST /Auth/request-reset-password`
Solicita un enlace para restablecer la contraseña.

- **Método**: `POST`
- **Cuerpo de la Solicitud**:
    ```json
    {
      "email": "user@example.com"
    }
    ```
- **Respuesta Exitosa** (`200`): Solicitud de restablecimiento enviada.
- **Códigos de error**: `400`, `404`, `429`, `500`

#### `POST /Auth/verify-reset-password`
Verifica y restablece la contraseña.

- **Método**: `POST`
- **Cuerpo de la Solicitud**:
    ```json
    {
      "email": "user@example.com",
      "newPassword": "new_password",
      "token": "reset_token"
    }
    ```
- **Respuesta Exitosa** (`200`): Contraseña restablecida.
- **Códigos de error**: `400`, `404`, `429`, `500`

#### `POST /Auth/logout`
Cierra la sesión del usuario autenticado.

- **Método**: `POST`
- **Respuesta Exitosa** (`200`): Sesión cerrada.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

Aquí está la documentación para los siguientes endpoints:

---

### `/City`

#### `GET /City`
Obtiene una lista de ciudades.

- **Método**: `GET`
- **Descripción**: Recupera una lista de todas las ciudades disponibles.
- **Respuesta Exitosa** (`200`):
    ```json
    [
      {
        "idCity": 1,
        "nameCity": "Ciudad Ejemplo",
        "idDepartment": 2,
        "departmentCity": "Departamento Ejemplo"
      }
    ]
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `POST /City`
Crea una nueva ciudad.

- **Método**: `POST`
- **Cuerpo de la Solicitud**:
    ```json
    {
      "nameCity": "Ciudad Nueva",
      "idDepartment": 2
    }
    ```
- **Respuesta Exitosa** (`200`): La ciudad fue creada exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `GET /City/{id}`
Obtiene los detalles de una ciudad específica.

- **Método**: `GET`
- **Parámetro**: `id` (int, requerido)
- **Respuesta Exitosa** (`200`):
    ```json
    {
      "idCity": 1,
      "nameCity": "Ciudad Ejemplo",
      "idDepartment": 2,
      "departmentCity": "Departamento Ejemplo"
    }
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `PUT /City/{id}`
Actualiza una ciudad específica.

- **Método**: `PUT`
- **Parámetro**: `id` (int, requerido)
- **Cuerpo de la Solicitud**:
    ```json
    {
      "nameCity": "Ciudad Actualizada",
      "idDepartment": 3
    }
    ```
- **Respuesta Exitosa** (`200`): La ciudad fue actualizada correctamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `DELETE /City/{id}`
Elimina una ciudad.

- **Método**: `DELETE`
- **Parámetro**: `id` (int, requerido)
- **Respuesta Exitosa** (`200`): La ciudad fue eliminada exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

---

### `/Department`

#### `GET /Department`
Obtiene una lista de departamentos.

- **Método**: `GET`
- **Descripción**: Recupera una lista de todos los departamentos.
- **Respuesta Exitosa** (`200`):
    ```json
    [
      {
        "idDepartment": 1,
        "nameDepartment": "Departamento Ejemplo"
      }
    ]
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `POST /Department`
Crea un nuevo departamento.

- **Método**: `POST`
- **Cuerpo de la Solicitud**:
    ```json
    {
      "nameDepartment": "Nuevo Departamento"
    }
    ```
- **Respuesta Exitosa** (`200`): El departamento fue creado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `GET /Department/{id}`
Obtiene los detalles de un departamento específico.

- **Método**: `GET`
- **Parámetro**: `id` (int, requerido)
- **Respuesta Exitosa** (`200`):
    ```json
    {
      "idDepartment": 1,
      "nameDepartment": "Departamento Ejemplo"
    }
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `PUT /Department/{id}`
Actualiza un departamento específico.

- **Método**: `PUT`
- **Parámetro**: `id` (int, requerido)
- **Cuerpo de la Solicitud**:
    ```json
    {
      "nameDepartment": "Departamento Actualizado"
    }
    ```
- **Respuesta Exitosa** (`200`): El departamento fue actualizado correctamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `DELETE /Department/{id}`
Elimina un departamento.

- **Método**: `DELETE`
- **Parámetro**: `id` (int, requerido)
- **Respuesta Exitosa** (`200`): El departamento fue eliminado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

---

### `/Map`

#### `GET /Map/Points`
Obtiene una lista de puntos de interés en el mapa.

- **Método**: `GET`
- **Descripción**: Recupera todos los puntos de interés disponibles en el mapa.
- **Respuesta Exitosa** (`200`):
    ```json
    [
      {
        "idPlace": 1,
        "namePlace": "Lugar Ejemplo",
        "description": "Descripción del lugar",
        "address": "Dirección del lugar",
        "link": "http://example.com",
        "latitude": 40.7128,
        "longitude": -74.0060,
        "rating": 4.5
      }
    ]
    ```
- **Códigos de error**: `400`, `404`, `429`, `500`

#### `GET /Map/Place/{id}`
Obtiene los detalles de un lugar específico en el mapa.

- **Método**: `GET`
- **Parámetro**: `id` (int, requerido)
- **Descripción**: Proporciona los detalles de un lugar identificado por su `id`.
- **Respuesta Exitosa** (`200`):
    ```json
    {
      "idPlace": 1,
      "namePlace": "Lugar Ejemplo",
      "latitude": 40.7128,
      "longitude": -74.0060,
      "address": "Dirección del lugar",
      "description": "Descripción detallada",
      "link": "http://example.com",
      "dateCreated": "2023-01-01T00:00:00Z",
      "dateModified": "2023-02-01T00:00:00Z",
      "cityName": "Ciudad Ejemplo",
      "stateName": "Estado Ejemplo",
      "activities": [
        {
          "idActivity": 1,
          "nameActivity": "Actividad Ejemplo",
          "urlIcon": "http://example.com/icon.png"
        }
      ]
    }
    ```
- **Códigos de error**: `400`, `404`, `429`, `500`

#### `GET /Map/Reviews/{id}`
Obtiene las reseñas de un lugar específico en el mapa.

- **Método**: `GET`
- **Parámetro**: `id` (int, requerido)
- **Descripción**: Recupera todas las reseñas asociadas a un lugar específico.
- **Respuesta Exitosa** (`200`):
    ```json
    [
      {
        "idReview": 1,
        "rate": 4.5,
        "comment": "Gran lugar para visitar",
        "dateCreated": "2023-01-01T00:00:00Z",
        "personName": "Juan Pérez"
      }
    ]
    ```
- **Códigos de error**: `400`, `404`, `429`, `500`

---

### `/Person`

#### `GET /Person`
Obtiene una lista de personas.

- **Método**: `GET`
- **Descripción**: Recupera una lista de todas las personas registradas.
- **Respuesta Exitosa** (`200`):
    ```json
    [
      {
        "idUser": 1,
        "userName": "Juan Pérez",
        "email": "juan@example.com",
        "roleName": "Usuario",
        "stateName": "Activo"
      }
    ]
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `GET /Person/{id}`
Obtiene los detalles de una persona específica.

- **Método**: `GET`
- **Parámetro**: `id` (int, requerido)
- **Descripción**: Proporciona los detalles de una persona específica por su `id`.
- **Respuesta Exitosa** (`200`):
    ```json
    {
      "idUser": 1,
      "userName": "Juan Pérez",
      "email": "juan@example.com",
      "roleName": "Usuario",
      "stateName": "Activo"
    }
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `PUT /Person/{id}`
Actualiza los detalles de una persona específica.

- **Método**: `PUT`
- **Parámetro**: `id` (int, requerido)
- **Cuerpo de la Solicitud**:
    ```json
    {
      "roleId": 2
    }
    ```
- **Respuesta Exitosa** (`200`): La persona fue actualizada exitosamente.
- **Códigos de error**

: `400`, `401`, `404`, `429`, `500`

#### `DELETE /Person/{id}`
Elimina una persona específica.

- **Método**: `DELETE`
- **Parámetro**: `id` (int, requerido)
- **Respuesta Exitosa** (`200`): La persona fue eliminada exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

---

### `/Picture`

#### `GET /Picture`
Obtiene una lista de imágenes.

- **Método**: `GET`
- **Descripción**: Recupera una lista de todas las imágenes disponibles.
- **Respuesta Exitosa** (`200`):
    ```json
    [
      {
        "idPicture": 1,
        "name": "Foto de ejemplo",
        "url": "http://example.com/foto.jpg",
        "typeName": "imagen"
      }
    ]
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `DELETE /Picture/{id}`
Elimina una imagen específica.

- **Método**: `DELETE`
- **Parámetro**: `id` (int, requerido)
- **Descripción**: Elimina una imagen identificada por su `id`.
- **Respuesta Exitosa** (`200`): La imagen fue eliminada exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

---

### `/Place`

#### `GET /Place`
Obtiene una lista de lugares.

- **Método**: `GET`
- **Descripción**: Recupera una lista de todos los lugares disponibles.
- **Respuesta Exitosa** (`200`):
    ```json
    [
      {
        "idPlace": 1,
        "namePlace": "Lugar Ejemplo",
        "cityName": "Ciudad Ejemplo",
        "stateName": "Estado Ejemplo",
        "link": "http://example.com"
      }
    ]
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `POST /Place`
Crea un nuevo lugar.

- **Método**: `POST`
- **Cuerpo de la Solicitud**:
    ```json
    {
      "namePlace": "Nuevo Lugar",
      "latitude": 40.7128,
      "longitude": -74.0060,
      "address": "Dirección del lugar",
      "description": "Descripción del lugar",
      "link": "http://example.com",
      "cityId": 1,
      "stateId": 2,
      "picture": "http://example.com/foto.jpg",
      "activities": [{"idActivity": 1}]
    }
    ```
- **Respuesta Exitosa** (`200`): El lugar fue creado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `GET /Place/{id}`
Obtiene los detalles de un lugar específico.

- **Método**: `GET`
- **Parámetro**: `id` (int, requerido)
- **Descripción**: Proporciona los detalles de un lugar específico por su `id`.
- **Respuesta Exitosa** (`200`):
    ```json
    {
      "idPlace": 1,
      "namePlace": "Lugar Ejemplo",
      "latitude": 40.7128,
      "longitude": -74.0060,
      "address": "Dirección del lugar",
      "description": "Descripción detallada",
      "link": "http://example.com",
      "cityId": 1,
      "stateId": 2,
      "activities": [
        {
          "idActivity": 1,
          "nameActivity": "Actividad Ejemplo"
        }
      ]
    }
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `PUT /Place/{id}`
Actualiza un lugar específico.

- **Método**: `PUT`
- **Parámetro**: `id` (int, requerido)
- **Cuerpo de la Solicitud**:
    ```json
    {
      "namePlace": "Lugar Actualizado",
      "latitude": 40.7128,
      "longitude": -74.0060,
      "address": "Nueva dirección",
      "description": "Nueva descripción",
      "link": "http://example.com/nuevo_link",
      "cityId": 3,
      "stateId": 4,
      "activities": [{"idActivity": 2}]
    }
    ```
- **Respuesta Exitosa** (`200`): El lugar fue actualizado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `DELETE /Place/{id}`
Elimina un lugar específico.

- **Método**: `DELETE`
- **Parámetro**: `id` (int, requerido)
- **Respuesta Exitosa** (`200`): El lugar fue eliminado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`


#### `GET /Place/Random`
Obtiene un lugar aleatorio.

- **Método**: `GET`
- **Descripción**: Recupera un lugar aleatorio de la base de datos.
- **Respuesta Exitosa** (`200`):
    ```json
    {
      "idPlace": 1,
      "namePlace": "Lugar Aleatorio",
      "latitude": 40.7128,
      "longitude": -74.0060,
      "address": "Dirección del lugar",
      "description": "Descripción del lugar aleatorio",
      "link": "http://example.com",
      "cityName": "Ciudad Ejemplo",
      "stateName": "Estado Ejemplo",
      "activities": [
        {
          "idActivity": 1,
          "nameActivity": "Actividad Ejemplo",
          "urlIcon": "http://example.com/icon.png"
        }
      ]
    }
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `GET /Place/GetStartCarrousel`
Obtiene una lista de lugares para el carrusel de inicio.

- **Método**: `GET`
- **Descripción**: Recupera una lista de lugares destacados para mostrar en un carrusel en la página de inicio.
- **Respuesta Exitosa** (`200`):
    ```json
    [
      {
        "name": "Lugar Destacado",
        "rating": 4.8,
        "url": "http://example.com/destacado.jpg"
      }
    ]
    ```
- **Códigos de error**: `400`, `404`, `429`, `500`

#### `GET /Place/GetListActivities`
Obtiene una lista de actividades de lugares.

- **Método**: `GET`
- **Descripción**: Recupera una lista de actividades asociadas a lugares.
- **Respuesta Exitosa** (`200`):
    ```json
    [
      {
        "idPlace": 1,
        "namePlace": "Lugar con Actividades",
        "cityName": "Ciudad Ejemplo",
        "rating": 4.5,
        "description": "Descripción del lugar",
        "image": "http://example.com/lugar.jpg",
        "activities": [
          {
            "idActivity": 1,
            "nameActivity": "Actividad Ejemplo",
            "urlIcon": "http://example.com/icon.png"
          }
        ]
      }
    ]
    ```
- **Códigos de error**: `400`, `404`, `429`, `500`

#### `POST /Place/Search`
Busca lugares en la base de datos.

- **Método**: `POST`
- **Descripción**: Permite realizar una búsqueda de lugares en función de ciertos criterios.
- **Cuerpo de la Solicitud**:
    ```json
    {
      "search": "palabra clave de búsqueda"
    }
    ```
- **Respuesta Exitosa** (`200`):
    ```json
    [
      {
        "idPlace": 1,
        "namePlace": "Lugar Encontrado",
        "cityName": "Ciudad Ejemplo",
        "rating": 4.7,
        "description": "Descripción del lugar encontrado",
        "image": "http://example.com/encontrado.jpg",
        "activities": [
          {
            "idActivity": 2,
            "nameActivity": "Actividad Relacionada"
          }
        ]
      }
    ]
    ```
- **Códigos de error**: `400`, `404`, `429`, `500`


---

### `/Review`

#### `GET /Review`
Obtiene una lista de reseñas.

- **Método**: `GET`
- **Descripción**: Recupera una lista de todas las reseñas disponibles.
- **Respuesta Exitosa** (`200`):
    ```json
    [
      {
        "idReview": 1,
        "rate": 4.5,
        "comment": "Excelente lugar",
        "dateCreated": "2023-01-01T00:00:00Z",
        "personName": "Juan Pérez"
      }
    ]
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `POST /Review`
Crea una nueva reseña.

- **Método**: `POST`
- **Cuerpo de la Solicitud**:
    ```json
    {
      "rate": 5,
      "comment": "Un lugar fantástico",
      "personId": 1,
      "placeId": 2
    }
    ```
- **Respuesta Exitosa** (`200`): La reseña fue creada exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `GET /Review/{id}`
Obtiene los detalles de una reseña específica.

- **Método**: `GET`
- **Parámetro**: `id` (int, requerido)
- **Descripción**: Proporciona los detalles de una reseña específica por su `id`.
- **Respuesta Exitosa** (`200`):
    ```json
    {
      "idReview": 1,
      "rate": 5,
      "comment": "Un lugar fantástico",
      "dateCreated": "2023-01-01T00:00:00Z",
      "personName": "Juan Pérez"
    }
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `PUT /Review/{id}`
Actualiza una reseña específica.

- **Método**: `PUT`
- **Parámetro**: `id` (int, requerido)
- **Cuerpo de la Solicitud**:
    ```json
    {
      "rate": 4,
      "comment": "Muy buen lugar, pero algo costoso"
    }
    ```
- **Respuesta Exitosa** (`200`): La reseña fue actualizada exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `DELETE /Review/{id}`
Elimina una reseña específica.

- **Método**: `DELETE`
- **Parámetro**: `id` (int, requerido)
- **Respuesta Exitosa** (`200`): La reseña fue eliminada exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `DELETE /ReviewByAdmin/{id}`
Elimina una reseña específica como administrador.

- **Método**: `DELETE`
- **Parámetro**: `id` (int, requerido)
- **Descripción**: Permite a un administrador eliminar una reseña específica, proporcionando razones y comentarios.
- **Cuerpo de la Solicitud**:
    ```json
    {
      "comment": "Comentario de la reseña eliminada",
      "reason": "Razón de la eliminación",
      "personEmail": "user@example.com"
    }
    ```
- **Respuesta Exitosa** (`200`): La reseña fue eliminada exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

---

### `/Role`

#### `GET /Role`
Obtiene una lista de roles.

- **Método**: `GET`
- **Descripción**: Recupera una lista de todos los roles disponibles.
- **Respuesta Exitosa** (`200`):
    ```json
    [
      {
        "idRole": 1,
        "nameRole": "Administrador"
      }
    ]
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `POST /Role`
Crea un nuevo rol.

- **Método**: `POST`
- **Cuerpo de la Solicitud**:
    ```json
    {
      "nameRole": "Moderador"
    }
    ```
- **Respuesta Exitosa** (`200`): El rol fue creado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `GET /Role/{id}`
Obtiene los detalles de un rol específico.

- **Método**: `GET`
- **Parámetro**: `id` (int, requerido)
- **Descripción**: Proporciona los detalles de un rol específico por su `id`.
- **Respuesta Exitosa** (`200`):
    ```json
    {
      "idRole": 1,
      "nameRole": "Administrador"
    }
    ```
- **Códigos de error**: `400`, `401

`, `404`, `429`, `500`

#### `PUT /Role/{id}`
Actualiza un rol específico.

- **Método**: `PUT`
- **Parámetro**: `id` (int, requerido)
- **Cuerpo de la Solicitud**:
    ```json
    {
      "nameRole": "Usuario"
    }
    ```
- **Respuesta Exitosa** (`200`): El rol fue actualizado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `DELETE /Role/{id}`
Elimina un rol específico.

- **Método**: `DELETE`
- **Parámetro**: `id` (int, requerido)
- **Respuesta Exitosa** (`200`): El rol fue eliminado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

---

### `/State`

#### `GET /State`
Obtiene una lista de estados.

- **Método**: `GET`
- **Descripción**: Recupera una lista de todos los estados.
- **Respuesta Exitosa** (`200`):
    ```json
    [
      {
        "idState": 1,
        "nameState": "Estado Ejemplo",
        "tableRelation": "relación_tabla"
      }
    ]
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `POST /State`
Crea un nuevo estado.

- **Método**: `POST`
- **Cuerpo de la Solicitud**:
    ```json
    {
      "nameState": "Nuevo Estado",
      "tableRelation": "relación_tabla"
    }
    ```
- **Respuesta Exitosa** (`200`): El estado fue creado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `GET /State/{id}`
Obtiene los detalles de un estado específico.

- **Método**: `GET`
- **Parámetro**: `id` (int, requerido)
- **Descripción**: Proporciona los detalles de un estado específico por su `id`.
- **Respuesta Exitosa** (`200`):
    ```json
    {
      "idState": 1,
      "nameState": "Estado Ejemplo",
      "tableRelation": "relación_tabla"
    }
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `PUT /State/{id}`
Actualiza un estado específico.

- **Método**: `PUT`
- **Parámetro**: `id` (int, requerido)
- **Cuerpo de la Solicitud**:
    ```json
    {
      "nameState": "Estado Actualizado",
      "tableRelation": "nueva_relación_tabla"
    }
    ```
- **Respuesta Exitosa** (`200`): El estado fue actualizado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `DELETE /State/{id}`
Elimina un estado específico.

- **Método**: `DELETE`
- **Parámetro**: `id` (int, requerido)
- **Respuesta Exitosa** (`200`): El estado fue eliminado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

---

### `/Status`

#### `GET /Status`
Obtiene el estado general del sistema.

- **Método**: `GET`
- **Descripción**: Recupera el estado del sistema, incluyendo la conexión a la base de datos y el tiempo de actividad.
- **Respuesta Exitosa** (`200`):
    ```json
    {
      "status": "OK",
      "version": "v1.0",
      "uptime": "48 horas",
      "databaseConnection": true,
      "timestamp": "2023-01-01T00:00:00Z"
    }
    ```
- **Códigos de error**: `400`, `404`, `429`, `500`

---

### `/TableRelation`

#### `GET /TableRelation`
Obtiene la relación de tablas.

- **Método**: `GET`
- **Descripción**: Recupera información de relaciones entre tablas.
- **Respuesta Exitosa** (`200`):
    ```json
    {
      "idTableRelation": "TR123",
      "tableRelation": "relación entre tablas"
    }
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

---

### `/Ticket`

#### `GET /Ticket`
Obtiene una lista de tickets.

- **Método**: `GET`
- **Descripción**: Recupera una lista de todos los tickets.
- **Respuesta Exitosa** (`200`):
    ```json
    [
      {
        "idTicket": 1,
        "affair": "Asunto del ticket",
        "dateCreated": "2023-01-01T00:00:00Z",
        "dateAnswered": "2023-01-02T00:00:00Z",
        "answeredBy": "Admin",
        "scalpAdmin": false,
        "personId": 2,
        "personName": "Juan Pérez",
        "personEmail": "juan@example.com",
        "stateName": "Activo",
        "stateId": 1,
        "typeName": "Tipo de ticket",
        "typeId": 1
      }
    ]
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `POST /Ticket`
Crea un nuevo ticket.

- **Método**: `POST`
- **Cuerpo de la Solicitud**:
    ```json
    {
      "affair": "Asunto del ticket",
      "personId": 1,
      "email": "usuario@example.com",
      "typeId": 2
    }
    ```
- **Respuesta Exitosa** (`200`): El ticket fue creado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `GET /Ticket/{id}`
Obtiene los detalles de un ticket específico.

- **Método**: `GET`
- **Parámetro**: `id` (int, requerido)
- **Descripción**: Proporciona los detalles de un ticket específico por su `id`.
- **Respuesta Exitosa** (`200`):
    ```json
    {
      "idTicket": 1,
      "affair": "Asunto del ticket",
      "dateCreated": "2023-01-01T00:00:00Z",
      "dateAnswered": "2023-01-02T00:00:00Z",
      "answeredBy": "Admin",
      "scalpAdmin": false,
      "personId": 2,
      "personName": "Juan Pérez",
      "personEmail": "juan@example.com",
      "stateName": "Activo",
      "stateId": 1,
      "typeName": "Tipo de ticket",
      "typeId": 1
    }
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `PUT /Ticket/{id}`
Actualiza un ticket específico.

- **Método**: `PUT`
- **Parámetro**: `id` (int, requerido)
- **Cuerpo de la Solicitud**:
    ```json
    {
      "response": "Respuesta al ticket",
      "answeredBy": "Admin",
      "email": "usuario@example.com"
    }
    ```
- **Respuesta Exitosa** (`200`): El ticket fue actualizado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `DELETE /Ticket/{id}`
Elimina un ticket específico.

- **Método**: `DELETE`
- **Parámetro**: `id` (int, requerido)
- **Respuesta Exitosa** (`200`): El ticket fue eliminado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `PUT /Ticket/Scalp/{id}`
Actualiza el estado de escalado de un ticket.

- **Método**: `PUT`
- **Parámetro**: `id` (int, requerido)
- **Descripción**: Permite actualizar el estado de escalado de un ticket para su manejo por un administrador.
- **Cuerpo de la Solicitud**:
    ```json
    {
      "scalpAdmin": true
    }
    ```
- **Respuesta Exitosa** (`200`): El estado de escalado fue actualizado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

---

### `/Type`

#### `GET /Type`
Obtiene una lista de tipos.

- **Método**: `GET`
- **Descripción**: Recupera una lista de todos los tipos disponibles.
- **Respuesta Exitosa** (`200`):
    ```json
    [
      {
        "idType": 1,
        "nameType": "Tipo de Ejemplo",
        "tableRelation": "relación_tabla"
      }
    ]
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `POST /Type`
Crea un nuevo tipo.

- **Método**: `POST`
- **Cuerpo de la Solicitud**:
    ```json
    {
      "nameType": "Nuevo Tipo",
      "tableRelation": "relación_tabla"
    }
    ```
- **Respuesta Exitosa** (`200`): El tipo fue creado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `GET /Type/{id}`
Obtiene los detalles de un tipo específico.

- **Método**: `GET`
- **Parámetro**: `id` (int, requerido)
- **Descripción**: Proporciona los detalles de un tipo específico por su `id`.
-

 **Respuesta Exitosa** (`200`):
    ```json
    {
      "idType": 1,
      "nameType": "Tipo de Ejemplo",
      "tableRelation": "relación_tabla"
    }
    ```
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `PUT /Type/{id}`
Actualiza un tipo específico.

- **Método**: `PUT`
- **Parámetro**: `id` (int, requerido)
- **Cuerpo de la Solicitud**:
    ```json
    {
      "nameType": "Tipo Actualizado",
      "tableRelation": "nueva_relación_tabla"
    }
    ```
- **Respuesta Exitosa** (`200`): El tipo fue actualizado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`

#### `DELETE /Type/{id}`
Elimina un tipo específico.

- **Método**: `DELETE`
- **Parámetro**: `id` (int, requerido)
- **Respuesta Exitosa** (`200`): El tipo fue eliminado exitosamente.
- **Códigos de error**: `400`, `401`, `404`, `429`, `500`
