# Configuración del entorno de pruebas

Este documento detalla la configuración del entorno necesario para la ejecución de las pruebas unitarias.

## Infraestructura de CI/CD

Se utilizará GitHub Actions como plataforma de integración continua.

- **Runners:** Se utilizarán runners de GitHub con el sistema operativo `ubuntu-24.04`.
- **Estrategia de Ramas:** Se seguirá una estructura de ramas `main/dev/dev-feature`.
- **Disparadores:** El flujo de trabajo se ejecutará ante cualquier `push` realizado por un miembro de la organización a cualquier rama.

## Workflow

El flujo de trabajo para las pruebas unitarias seguirá las siguientes etapas:

1. **Build:** Compilación del código fuente y preparación de artefactos.
2. **Unit Testing:** Ejecución de la suite de pruebas unitarias utilizando JUnit 5.
3. **Coverage:** Generación de informes de cobertura con Jacoco.

## Configuración de Software y Entorno

Para replicar el entorno de pruebas localmente o en el CI, se requieren los siguientes componentes:

### Requisitos de Software
- **Java JDK 17:** Distribución Temurin.
- **Gradle:** Utilizado como herramienta de construcción (gestión de dependencias y ejecución de tareas).
- **Node.js:** Versión 22.x (gestionada automáticamente por el plugin de Gradle para las tareas de frontend).
- **Docker:** Para la ejecución de **Testcontainers**.

### Base de Datos y Servicios
- **PostgreSQL:** Las pruebas utilizan contenedores efímeros de PostgreSQL gestionados por Testcontainers. Se soportarán oficialmente las versiones 10, 15 y 16.
- **Testcontainers:** Facilita la creación y destrucción automática de los servicios necesarios, garantizando la **replicabilidad** de las pruebas en cualquier entorno que soporte Docker.

### Procedimientos de Prueba
- **Setup:** El entorno se configurará automáticamente mediante el comando `./gradlew build`.
- **Ejecución:** Las pruebas se lanzarán como parte del ciclo de vida de Gradle.
- **Limpieza:** Los contenedores de Docker se eliminarán automáticamente al finalizar las pruebas.
- **Reportes:** Los resultados de las pruebas se generarán en formato XML y HTML.
