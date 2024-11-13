Este proyecto utilizando el framework .NET Core 8 y una base de datos en Postgresql se ha desarrollado con un enfoque en mantener un alto estándar de calidad de código, seguridad, rendimiento, monitorización y despliegue automatizado, aprovechando tecnologías y patrones de diseño. A continuación se detallan las principales características:

## 1. Calidad del Código

- **Código Limpio y Principios SOLID**  
  Se han seguido las mejores prácticas de Clean Code y los principios SOLID para garantizar la mantenibilidad y escalabilidad del código. Se aplicaron patrones de diseño como **repositorios**, **servicios** y, principalmente, la **arquitectura cebolla** (onion architecture).  
  > La arquitectura cebolla fue elegida para promover una estructura de código modular y desacoplada, lo cual permite mejorar la testabilidad y la flexibilidad del sistema frente a otras arquitecturas.

- **Análisis Estático**  
  Se utilizó la herramienta **Codacy** para realizar un análisis estático del código, lo que permite detectar problemas potenciales y mejorar la calidad del repositorio.

- **Validaciones**  
  Todas las entradas de datos se validan utilizando **FluentValidation** para asegurar que cumplen con los requisitos de la aplicación.

## 2. Seguridad

- **Autenticación y Autorización**  
  Implementación de **JWT** para autenticación y gestión de sesiones de usuario mediante **Cookies** que incluyen el JWT de autenticación y un refresh-token. Para el proceso de restablecimiento de contraseña, se utiliza un JWT adicional para validar la transacción.

- **CORS (Cross-Origin Resource Sharing)**  
  La configuración de CORS permite solicitudes solo desde el dominio del frontend `biokudi.site`, evitando ataques XSRF.

- **Rate Limiting**  
  Se estableció una limitación de solicitudes por usuario para prevenir ataques de denegación de servicio (DoS). Si se supera la cantidad de solicitudes permitidas por minuto, se devuelve un error **429**.

- **SQL Injection**  
  Con **Entity Framework** (ORM para PostgreSQL) se asegura una capa de protección contra ataques de inyección SQL.

- **Validación de Entradas y Prevención de XSS**  
  Todas las entradas de usuario se sanitizan para prevenir ataques XSS (Cross-Site Scripting).

- **HTTPS y Seguridad DNS**  
  Todo el tráfico de la API se transmite mediante **HTTPS**, y **Cloudflare** se utiliza para asegurar el sistema en el nivel DNS.

- **Encriptación Asimétrica RSA**  
  La encriptación de datos sensibles entre el frontend y la API se realiza mediante el método asimétrico **RSA**, proporcionando una llave pública para encriptar en el frontend y una llave privada para desencriptar en el backend.

- **Manejo de Captcha**  
  Se utiliza Captcha para fortalecer la seguridad y verificar la autenticidad de los usuarios, previniendo el spam y accesos automatizados no deseados.

- **Excepciones Personalizadas Globales**  
  Se han configurado excepciones personalizadas para el manejo de errores no contemplados, como validaciones, datos o rutas no encontradas, errores de la base de datos y violaciones a reglas de negocio.

## 3. Rendimiento

- **Compresión de Respuestas**  
  Configurada la **compresión de respuestas** utilizando **Response Compression** para reducir el tamaño de los datos transmitidos y mejorar los tiempos de respuesta.

- **Caching**  
  - **Caché en Memoria:** Utilizado para almacenar diccionarios y datos estáticos de la aplicación, reduciendo la carga en la base de datos.
  - **Output Caching:** Implementado en los controladores para optimizar el rendimiento y reducir la carga del servidor.

- **Minimización de Payload**  
  La serialización se realiza con **System.Text.Json** en lugar de **Newtonsoft.Json**, mejorando la velocidad y reduciendo el tamaño del payload al ignorar valores nulos o propiedades innecesarias.

- **Result Pattern**  
  Implementado para optimizar el manejo de errores y mejorar la eficiencia en la respuesta de la aplicación.

## 4. Monitorización y Logging

- **Logging Estructurado**  
  Configuración de **Serilog** para captura de errores y eventos importantes de manera estructurada, lo que facilita el análisis de logs.

- **Monitorización y Alertas**  
  El servicio **BetterStack** permite monitorear la salud de la aplicación, ver métricas de rendimiento y acceder a los logs de forma remota.  
  _[Ver estado del sistema en BetterStack](https://status.biokudi.site)_

## 5. Ciclo de Desarrollo CI/CD

- **Integración Continua y Despliegue Continuo (CI/CD)**  
  Configurado un pipeline de **CI/CD** mediante **GitHub Actions** para automatizar la compilación, pruebas y despliegue en el hosting. Esto asegura despliegues consistentes y minimiza errores humanos.

- **Swagger**
  Se utilizó Swagger y Redoc para la generación automática de documentación sobre los endpoints del sistema para revisión y testeo.

## 6. Otras Características

- **Manejo de Archivos en Base64**  
  Los archivos se gestionan y almacenan utilizando codificación **Base64** para una transmisión segura y consistente.

- **Inyección de Dependencias**  
  El sistema implementa inyección de dependencias para mejorar la modularidad y permitir un desarrollo más ágil y estructurado.

---

## NuGet Packages Utilizados

- **BCrypt.Net-Next** - Versión 4.0.3
- **DnsClient** - Versión 1.8.0
- **FluentValidation.AspNetCore** - Versión 11.3.0
- **HtmlSanitizer** - Versión 8.1.870
- **Microsoft.AspNetCore.Authentication.JwtBearer** - Versión 8.0.10
- **Microsoft.AspNetCore.Mvc.NewtonsoftJson** - Versión 8.0.10
- **Microsoft.EntityFrameworkCore** - Versión 8.0.10
- **Microsoft.EntityFrameworkCore.Design** - Versión 8.0.10
- **Microsoft.EntityFrameworkCore.Tools** - Versión 8.0.10
- **Microsoft.Extensions.Caching.Memory** - Versión 8.0.1
- **Npgsql.EntityFrameworkCore.PostgreSQL** - Versión 8.0.10
- **NSwag.AspNetCore** - Versión 14.1.0
- **NSwag.Core** - Versión 14.1.0
- **Serilog.AspNetCore** - Versión 8.0.3
- **Serilog.Sinks.Http** - Versión 9.0.0
- **Swashbuckle.AspNetCore** - Versión 6.9.0

---

## Hardware y Software Utilizado para Desarrollo y Testeo

### Hardware
- **Sistema Operativo:** Windows 11 Home
- **Procesador:** Intel Core i5-1035G1 – 1.2GHz
- **Memoria RAM:** 16 GB
- **Almacenamiento:** SSD 256 GB
- **Conexión a Internet:** Banda ancha con al menos 10 Mbps de descarga y carga
- **Tarjeta Gráfica:** Integrada Intel UHD Graphics 
- **Resolución de Pantalla:** Mínimo 1024x600 píxeles

### Software 
- **Microsoft Visual Studio 2022:**  
  Principal IDE para desarrollo en .NET.

- **PostgreSQL:**  
  Gestión y manipulación de la base de datos.

- **pgAdmin:**  
  Herramientas para administrar, configurar y supervisar bases de datos PostgreSQL.

- **Visor de Archivos PDF:**  
  Necesario para la visualización de documentos PDF.

- **Navegador web**
  Los navegadores web en los que se realizaron pruebas mediante Swagger fueron: Google Chrome, Microsoft Edge, Mozilla Firefox y Opera, todos en sus últimas versiones a noviembre del 2024-