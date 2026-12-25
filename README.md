# PersonApp · arquitectura hexagonal

![Java](https://img.shields.io/badge/Java-11-E76F00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7-6DB33F?logo=springboot&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-10.5-003545?logo=mariadb&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4.4-47A248?logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
[![Licencia Apache 2.0](https://img.shields.io/badge/licencia-Apache%202.0-1A7F37)](LICENSE)

**Un mismo núcleo de negocio con dos entradas (API REST y consola) y dos bases de datos (MariaDB y MongoDB) que se eligen en cada petición.**

[Correrlo](#correrlo) · [API](#api) · [Autoría](#autoría) · [Informe del laboratorio (PDF)](Laboratorio%202%20Arquitectura%20de%20Software.pdf) · [English](#english)

![Documentación de la API en Swagger](docs/img/swagger.webp)

## Qué hace

Crea, consulta, edita y elimina personas, profesiones, teléfonos y estudios. Las reglas están en el centro y no saben si los datos llegan por HTTP o por consola, ni en qué base se guardan.

```mermaid
flowchart LR
    R[API REST<br/>rest-input-adapter] --> PI
    C[Consola<br/>cli-input-adapter] --> PI
    subgraph Núcleo
        PI([Puertos de entrada]) --> U[Casos de uso<br/>application]
        U --> D[Entidades<br/>domain]
        U --> PO([Puertos de salida])
    end
    PO --> M[(MariaDB<br/>maria-output-adapter)]
    PO --> G[(MongoDB<br/>mongo-output-adapter)]
```

| Módulo | Qué contiene |
|---|---|
| `domain` | Entidades: persona, profesión, teléfono y estudio |
| `application` | Puertos y casos de uso |
| `rest-input-adapter` | Controladores REST y documentación con Swagger |
| `cli-input-adapter` | Menús de consola |
| `maria-output-adapter` | Persistencia en MariaDB con Spring Data JPA |
| `mongo-output-adapter` | Persistencia en MongoDB con Spring Data MongoDB |
| `common` | Anotaciones, excepciones y la opción de base de datos |

## Correrlo

Solo necesitas Docker. La primera vez tarda unos minutos, porque descarga las imágenes y compila el proyecto.

```bash
git clone https://github.com/Jairo-Andres/Lab2-Servicio-WEB-en-Hexagonal.git
cd Lab2-Servicio-WEB-en-Hexagonal

# 1. Bases de datos
docker compose up -d mariadb mongodb

# 2. Usuario de MongoDB (solo la primera vez, unos segundos después del paso 1)
docker compose exec -T mongodb mongo < scripts/persona_ddl_mongo.js

# 3. API REST, en http://localhost:3000
docker compose up -d rest

# 4. Opcional: la consola
docker compose run --rm cli
```

La documentación interactiva queda en <http://localhost:3000/swagger-ui/index.html>. Las tablas de MariaDB se crean solas. Para apagar todo: `docker compose down`.

## API

En las rutas, `{database}` es `MARIA` o `MONGO`. Al crear, la base va en el campo `database` del cuerpo.

| Recurso | Consultar | Crear | Editar | Eliminar |
|---|---|---|---|---|
| Persona `/api/v1/persona` | `GET /{database}` | `POST` | `PUT /{database}/{dni}` | `DELETE /{database}/{dni}` |
| Profesión `/api/v1/profession` | `GET /{database}` | `POST` | `PUT /{database}/{id}` | `DELETE /{database}/{id}` |
| Teléfono `/api/v1/phone` | `GET /{database}` | `POST` | `PUT /{number}` | `DELETE /{number}/{database}` |
| Estudio `/api/v1/study` | `GET /{database}` | `POST` | `PUT /{personId}/{professionId}` | `DELETE /{database}/{personId}/{professionId}` |

```bash
curl -X POST http://localhost:3000/api/v1/persona \
  -H 'Content-Type: application/json' \
  -d '{"dni":"123","firstName":"Ana","lastName":"Ruiz","age":"30","sex":"F","database":"MONGO"}'

curl http://localhost:3000/api/v1/persona/MONGO
```

## Autoría

Laboratorio 2 de Arquitectura de Software, Pontificia Universidad Javeriana, 2024. Lo hicimos **Isabella Blanco Chaparro** y **Jairo Andrés Sierra Combariza**.

Partimos de [personapp-hexa-spring-boot](https://github.com/andres-karoll/personapp-hexa-spring-boot), la plantilla del curso, que traía los módulos y el inicio de persona. Sobre ella añadimos los casos de uso, puertos y adaptadores de profesión, teléfono y estudio, el resto de operaciones de persona, los menús de consola, las rutas REST y el despliegue con Docker.

## Límites conocidos

- No tiene pruebas automáticas.
- Las credenciales de las bases son de ejemplo y están en el código: sirven para el laboratorio, no para producción.
- MongoDB arranca sin exigir autenticación, pero la aplicación sí se identifica. Por eso hace falta el paso 2.

## English

University lab on hexagonal architecture (ports and adapters). One business core serves two inputs, a REST API and a command-line menu, and two databases, MariaDB and MongoDB, chosen on every request.

- **Stack:** Java 11, Spring Boot 2.7, Spring Data JPA and MongoDB, Swagger, Maven multi-module, Docker Compose.
- **Team:** Isabella Blanco Chaparro and Jairo Andrés Sierra Combariza, starting from the [course template](https://github.com/andres-karoll/personapp-hexa-spring-boot).
- **Run it:** follow the four Docker commands [above](#correrlo).
