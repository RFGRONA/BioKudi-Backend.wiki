# Metodologías
## Onion Architecture
La **Onion Architecture** (Arquitectura en Cebolla) es un enfoque de diseño de software que favorece la separación de responsabilidades y la independencia entre capas. Esta arquitectura promueve un acoplamiento bajo y la alta cohesión, permitiendo que las dependencias fluyan hacia adentro, es decir, las capas internas no dependen de las externas. Las capas principales son: 

- **Capa de Dominio**: Contiene la lógica de negocio central y las entidades del dominio.
- **Capa de Aplicación**: Gestiona las operaciones que involucran reglas de negocio aplicadas a las entidades.
- **Capa de Infraestructura**: Proporciona las implementaciones para el acceso a datos, integraciones externas y otros servicios.
- **Capa de Interfaz de Usuario (UI)**: Maneja la interacción con el usuario o con otros sistemas.

![Esquema Onion Architecture](https://i.ibb.co/0VSv051/OIP.jpg)

Este enfoque permite que la lógica de negocio esté protegida y sea independiente de detalles externos como frameworks o bases de datos.

# Organización del proyecto
## Carpetas
### Domain:
- **Entities**:
  Se definen las entidades (objetos con sus respectivos atributos) que requiere el proyecto, incluyendo la lógica de negocio propia de cada entidad, como validaciones y comportamientos específicos.
- **Interfaces**:
  Se establecen las interfaces que describen las operaciones necesarias para interactuar con los datos. Estas interfaces definen el contrato, pero no su implementación.
- **Services**:
  Contienen la lógica de negocio que involucra varias entidades y que gestiona procesos más complejos dentro del dominio.

### Application:
- **DTOs**:
  Se definen los Data Transfer Objects (DTOs) para intercambiar datos entre el frontend y las entidades del dominio. Los DTOs tienen como objetivo evitar exponer información innecesaria del dominio, limitando los datos que se envían o reciben.
- **Mappings**:
  Se definen los perfiles de mapeo para convertir entidades de dominio a DTOs y viceversa, facilitando la transformación de los objetos de manera consistente.
- **Interfaces**:
  Se declaran las interfaces necesarias para gestionar los datos entre las capas de dominio y la infraestructura, sin implementar directamente la lógica de manejo de datos.
- **Services**:
  Implementan los procesos definidos en las interfaces de la capa de aplicación, haciendo uso de la lógica de negocio de la capa de dominio. Los servicios retornan los datos transformados en DTOs hacia la capa de presentación.

### Infrastructure:
- **Data**:
  Se almacenan las clases generadas por el ORM (como Entity Framework) para gestionar la comunicación entre la base de datos y el proyecto. También incluye los scripts para la creación y gestión de la base de datos (PostgreSQL).
- **Repositories**:
  Implementan las funcionalidades definidas en las interfaces de dominio para interactuar con la base de datos, aplicando patrones de repositorio y unidad de trabajo.
- **ExternalServices**:
  Se definen e implementan los servicios que interactúan con agentes externos, como APIs de terceros o servicios externos a la aplicación.

### UI:
- **Controllers**:
  Se definen los controladores que manejan las solicitudes entrantes desde el frontend y responden con los datos necesarios. Los controladores interactúan con los servicios de la capa de aplicación, que a su vez utilizan la lógica de negocio del dominio para procesar las solicitudes.

## Conexión a la base de datos:
Para el correcto funcionamiento del proyecto en un entorno de desarrollo local, es necesario establecer la cadena de conexión en el archivo _appsettings.Development.json_. El formato básico de la cadena de conexión es el siguiente:

```json
{
  "ConnectionStrings": {
    "ConnectionString": "Host=<IP o dominio>;Port=<puerto>;Database=<nombre_bd>;Username=<usuario>;Password=<contraseña>"
  }
}
```

Debe proporcionar los detalles correspondientes para conectarse a una base de datos local o a una base de datos de pruebas configurada para el entorno de desarrollo.