# FanCollector · Backend
API REST para gestionar colecciones públicas y privadas, compartir plantillas reutilizables y registrar los ítems de cada usuario.

Desarrollada con Java 21 y Spring Boot, conectada al [frontend de FanCollector](https://github.com/NereaTM/FanCollector-React).

## Tecnologías utilizadas
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring](https://img.shields.io/badge/spring-%236DB33F.svg?style=for-the-badge&logo=spring&logoColor=white)
![Maven](https://img.shields.io/badge/Apache%20Maven-C71A36?style=for-the-badge&logo=Apache%20Maven&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=Spring-Security&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=JSON%20web%20tokens&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=Cloudinary&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![JUnit5](https://img.shields.io/badge/JUnit5-25A162?style=for-the-badge&logo=junit5&logoColor=white)
![Mockito](https://img.shields.io/badge/Mockito-78A641?style=for-the-badge)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Amazon EKS](https://img.shields.io/badge/Amazon_EKS-FF9900?style=for-the-badge&logo=amazoneks&logoColor=white)

## Funcionalidades
- Gestión de usuarios, colecciones e ítems.
- Colecciones públicas y privadas, con búsqueda y filtros.
- Plantillas compartidas que cada usuario puede incorporar a sus colecciones.
- Seguimiento individual de ítems, cantidades, estados y visibilidad.
- Colecciones favoritas.
- Autenticación JWT y permisos según rol, propiedad y visibilidad del recurso.
- Gestión de imágenes con Cloudinary.
- Validación de datos y manejo centralizado de errores.

## Arquitectura
Arquitectura por capas con controladores REST, servicios y repositorios Spring Data JPA. Los DTOs separan las peticiones y respuestas de las entidades de persistencia, utilizando ModelMapper para las conversiones.

## Requisitos previos
Antes de ejecutar el proyecto, asegúrate de tener instalado:
- **Java 21** (JDK) [Descargar aquí](https://www.oracle.com/java/technologies/downloads/#java21)
- **Docker Desktop** [Descargar aquí](https://www.docker.com/products/docker-desktop/)
- **Maven 3.8+** [Descargar aquí](https://maven.apache.org/download.cgi)
- **Git** (Si quieres clonar el repositorio)
- **Cliente de base de datos** (opcional solo si quieres visualizar la bd)
- **Make** — en Windows instalar via Chocolatey: `choco install make` (no es obligatorio, puedes lanzar los comandos directamente desde la consola en vez de usar el Makefile)

## Estructura del proyecto
- **/config**: Configuración (ModelMapper)
- **/controller**: Controladores REST y rutas HTTP
- **/domain**: Entidades JPA
- **/dto**: Entrada/salida de datos
- **/exception**: Excepciones personalizadas
- **/repository**: Repositorios JPA
- **/security**: Configuración JWT y autenticación
- **/service**: Lógica de negocio 
- **/util**: Utilidades y lógica de imágenes

### Endpoints
- **Autenticación** (`/auth`)
- **Usuarios** (`/usuarios`)
- **Colecciones** (`/colecciones`)
- **Items** (`/items`)
- **Usuario-Item** (`/usuario-items`)
- **Usuario-Coleccion** (`/usuario-colecciones`)

## Instalación y arranque

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/NereaTM/FanCollector-SpringBoot.git
   cd FanCollector-SpringBoot
   ```

2. **Crear el archivo `application-dev.properties`** en `src/main/resources/`.  
   Este archivo está en `.gitignore` y no se incluye en el repositorio porque contiene credenciales locales. Puedes usar `application-prod.properties` como referencia de la estructura, sustituyendo las variables por los valores directamente:
   ```properties
   spring.datasource.url=jdbc:mariadb://localhost:3307/fancollector_dev?serverTimezone=UTC
   spring.datasource.driver-class-name=org.mariadb.jdbc.Driver
   spring.datasource.username=fancollector_user
   spring.datasource.password=tu_password

   spring.jpa.hibernate.ddl-auto=update

   jwt.secret=una_clave_larga_minimo_32_caracteres
   jwt.expiration=86400

   cloudinary.cloud-name=tu_cloud_name
   cloudinary.api-key=tu_api_key
   cloudinary.api-secret=tu_api_secret
   cloudinary.folder=fancollector-desarrollo
   ```

3. **Crear archivo `.env`** en la raíz del proyecto.

`.env.dev`:
   ```env
   MARIADB_USER=fancollector_user
   MARIADB_PASSWORD=tu_password
   MARIADB_DATABASE=fancollector
   MARIADB_ROOT_PASSWORD=root_password
   ```
   `.env.prod`:
   ```env
   # DB
   MARIADB_DATABASE=fancollector
   MARIADB_ROOT_PASSWORD=tu_root_password
   MARIADB_USER=fancollector_user
   MARIADB_PASSWORD=tu_password

   # JWT
   JWT_SECRET=una_clave_larga_minimo_32_caracteres
   JWT_EXPIRATION=86400

   # IMAGEN
   CLOUDINARY_CLOUD_NAME=tu_cloud_name
   CLOUDINARY_API_KEY=tu_api_key
   CLOUDINARY_API_SECRET=tu_api_secret
   CLOUDINARY_FOLDER=fancollector
   ```

### Entornos

### Desarrollo
Levanta la BD en Docker y arranca la API desde el IDE con el perfil `dev`. En IntelliJ: Run > Edit... Configurations > Active profiles: `dev`.

_No necesitas crear la base de datos manualmente, Docker Compose la crea automáticamente._
   ```bash
   make dev          # levanta la BD
   make stop-dev     # para la BD
   ```
O sin Makefile:
   ```bash
   docker compose --env-file .env.dev -f docker-compose.dev.yaml up -d
   docker compose -f docker-compose.dev.yaml down
   ```

### Producción
Levanta la BD y la API juntas en Docker. Requiere `.env.prod` en la raíz.
   ```bash
   make prod         # levanta todo
   make stop-prod    # para todo
   ```
O sin Makefile:
   ```bash
   docker compose --env-file .env.prod up --build -d
   docker compose down
   ```

La API estará disponible en `http://localhost:8080`

## Autenticación y permisos

La API utiliza JWT. Tras registrarte e iniciar sesión, incluye el token en las peticiones protegidas:

```http
Authorization: Bearer <token>
```

Los permisos combinan el rol del usuario, la propiedad del recurso y su visibilidad.

| Rol | Acceso general |
| --- | --- |
| ADMIN | Administración de usuarios, roles y contenido público y privado. |
| MODS | Funciones de usuario y moderación de contenido público. |
| USER | Gestión de sus colecciones, ítems y perfil. |
| Sin autenticación | Registro y consulta de colecciones públicas. |

## Testing

- Tests unitarios de servicios con JUnit 5 y Mockito.
- Tests de controladores con MockMvc.
- Casos de prueba de validaciones, permisos, recursos inexistentes y relaciones duplicadas.
- Colección de Postman ejecutada con Newman en un workflow de integración.

Las pruebas se encuentran en `src/test/` y las colecciones de Postman en `docs/postman/`.

## Colección de Postman
[Ver Postman](https://github.com/NereaTM/FanCollector/tree/develop/docs/README.md)

## CI/CD
- Dockerfile multietapa: compilación con Maven y ejecución con Java 21.
- Docker Compose para iniciar la API y MariaDB, con persistencia de datos y comprobación de disponibilidad de la base de datos.
- Manifiestos de Kubernetes en `k8s/`.
- Workflow de despliegue que construye la imagen, la publica en Docker Hub y aplica el Deployment en Amazon EKS.
- Workflow de integración que levanta los servicios y ejecuta la colección de Postman con Newman en las pull requests a `main` y `develop`.

El despliegue en EKS requiere un clúster existente y los secretos correspondientes configurados en GitHub Actions.
