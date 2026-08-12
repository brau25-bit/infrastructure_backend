# Manga Scraping & Library API

Sistema de microservicios para **scraping, descarga y gestión de mangas**, construido con Python, Node.js, PostgreSQL, RabbitMQ y Docker.

El proyecto separa las responsabilidades de scraping, procesamiento de descargas y exposición de la API, utilizando comunicación mediante HTTP y RabbitMQ.

---

## Arquitectura

El sistema está compuesto por tres servicios principales:

* **Scraping API** — Obtiene y procesa información desde diferentes fuentes de manga.
* **Library API** — Expone los recursos de la biblioteca mediante una API REST.
* **Worker** — Procesa tareas asíncronas relacionadas con la descarga y almacenamiento de mangas.

La comunicación interna se realiza mediante una red privada de Docker.

```text
                              Internet
                                  │
                                  ▼
                         ┌─────────────────┐
                         │   Scraping API  │
                         │    FastAPI      │
                         └────────┬────────┘
                                  │
                             HTTP / Scraping
                                  │
                                  ▼
                           External Sources
                         ┌─────────────────┐
                         │    Manga Sites  │
                         └─────────────────┘


                         Private Backend
                       ─────────────────────

                  ┌──────────────────────────┐
                  │       Library API        │
                  │      Node + Express      │
                  └────────────┬─────────────┘
                               │
                    ┌──────────┼──────────┐
                    │          │          │
                    ▼          ▼          ▼
              PostgreSQL    RabbitMQ    Scraping API
                              │
                              ▼
                         ┌─────────┐
                         │ Worker  │
                         │ Node/TS │
                         └────┬────┘
                              │
                              ▼
                         Manga Storage
```

---

# Servicios

## Scraping API

Servicio encargado de obtener información desde las diferentes fuentes de manga.

### Responsabilidades

* Obtener páginas de manga.
* Realizar requests HTTP.
* Parsear HTML.
* Extraer información de series y capítulos.
* Implementar parsers específicos para cada fuente.
* Proporcionar una API interna para el resto de servicios.

### Tecnologías

* Python
* FastAPI
* Uvicorn
* HTTPX
* BeautifulSoup
* lxml
* aio-pika

---

## Library API

API REST encargada de gestionar la información almacenada en la biblioteca.

### Responsabilidades

* Exponer información de mangas.
* Exponer información de capítulos.
* Servir imágenes almacenadas.
* Gestionar consultas relacionadas con la biblioteca.
* Comunicarse con PostgreSQL.
* Comunicarse con el sistema de scraping.

### Tecnologías

* Node.js
* TypeScript
* Express
* PostgreSQL
* pnpm

---

## Worker

Servicio encargado de ejecutar tareas asíncronas.

### Responsabilidades

* Consumir mensajes de RabbitMQ.
* Procesar mangas descubiertos.
* Descargar capítulos.
* Descargar imágenes.
* Crear la estructura de almacenamiento.
* Guardar información en PostgreSQL.

### Tecnologías

* Node.js
* TypeScript
* RabbitMQ
* PostgreSQL
* pnpm

---

# Infraestructura

El sistema utiliza los siguientes servicios de infraestructura:

## PostgreSQL

Base de datos principal del sistema.

Almacena información relacionada con:

* Series
* Capítulos
* Imágenes
* Metadatos

---

## RabbitMQ

Sistema de mensajería utilizado para desacoplar las tareas de scraping y descarga.

Las principales colas utilizadas son:

```text
series.discovered.queue
chapter.download.queue
```

El flujo general es:

```text
Scraping
   │
   ▼
Series discovered
   │
   ▼
RabbitMQ
   │
   ▼
Worker
   │
   ▼
Download
```

---

# Redes Docker

El proyecto utiliza dos redes con responsabilidades diferentes.

## Backend

La red `backend` es una red privada utilizada para la comunicación entre servicios.

```yaml
backend:
  internal: true
```

Los servicios conectados a esta red pueden comunicarse entre ellos mediante los nombres de servicio de Docker.

Ejemplo:

```text
postgres:5432
rabbitmq:5672
scraping:8000
```

Los servicios que no necesitan acceso a Internet permanecen únicamente dentro de esta red.

---

## Internet

El servicio de scraping necesita acceder a sitios externos.

Por este motivo utiliza una segunda red:

```text
internet
```

El scraper está conectado a ambas redes:

```text
scraping
   │
   ├── backend
   │
   └── internet
```

Esto permite que el scraper:

* Acceda a PostgreSQL/RabbitMQ/API mediante `backend`.
* Acceda a sitios externos mediante `internet`.

Los demás servicios no necesitan acceso directo a Internet.

---

# Docker Compose

La infraestructura se administra mediante Docker Compose.

Los servicios principales son:

```text
worker
api-library
scraping
postgres
rabbitmq
adminer
```

Los servicios pueden estar distribuidos en diferentes archivos Compose, siempre que compartan la red externa `backend`.

---

# Variables de entorno

El proyecto utiliza variables de entorno para evitar almacenar configuración directamente en el código.

Ejemplo de `.env`:

```env
# PostgreSQL
POSTGRES_USER=postgre
POSTGRES_PASSWORD=your_password
POSTGRES_DB=manga

# Library API
PORT=8001
DATABASE_URL=postgresql://postgre:your_password@postgres:5432/manga

# Manga storage
SERIES_PATH=/app/manga

# RabbitMQ
RABBITMQ_URL=amqp://guest:guest@rabbitmq:5672/

# Queues
SERIES_QUEUE=series.discovered.queue
CHAPTER_QUEUE=chapter.download.queue

# Scraping sources
MANHWA18_BASE_URL=https://manhwa18.cc/
TOONILY_BASE_URL=https://toonily.com/
MANGABUDDY_BASE_URL=https://mangak.io/
```

> No se debe subir el archivo `.env` al repositorio.

Agregar:

```gitignore
.env
.env.*
```

al `.gitignore`.

---

# Volúmenes

Los archivos descargados se almacenan mediante un bind mount.

Por ejemplo:

```yaml
volumes:
  - ./series:/app/manga
```

Esto permite que:

```text
Host
└── ./series
       │
       ▼
Container
└── /app/manga
```

Los archivos permanecen disponibles aunque el contenedor sea recreado.

La ruta del host puede cambiar dependiendo del entorno donde se despliegue el proyecto.

---


# Health Checks

Los servicios que exponen APIs utilizan health checks para comprobar su disponibilidad.

Ejemplo:

```text
GET /health
```

Una respuesta exitosa debe devolver:

```http
200 OK
```

Esto permite que Docker determine si el servicio está disponible.

---

# Desarrollo

## Requisitos

Instalar:

* Docker
* Docker Compose
* Git

No es necesario instalar Node.js o Python en el host para ejecutar los servicios mediante Docker.

---

## Clonar el proyecto

```bash
git clone <repository-url>
cd <project-directory>
```

---

## Configurar variables de entorno

Crear:

```bash
cp .env.example .env
```

Editar las variables:

```bash
nano .env
```

---

## Crear la red backend

La red privada se crea una sola vez:

```bash
docker network create \
  --driver bridge \
  --internal \
  backend
```

Comprobar:

```bash
docker network inspect backend
```

---

## Iniciar los servicios

```bash
docker compose up -d
```

Para reconstruir las imágenes:

```bash
docker compose up -d --build
```

Para recrear completamente los contenedores:

```bash
docker compose up -d --force-recreate
```

---

# Administración

Ver contenedores:

```bash
docker ps
```

Ver logs:

```bash
docker compose logs -f
```

Logs de un servicio:

```bash
docker compose logs -f scraping
```

Entrar a un contenedor:

```bash
docker exec -it <container> sh
```

Ver variables de entorno:

```bash
docker exec <container> env
```

Ver redes:

```bash
docker network ls
```

Inspeccionar una red:

```bash
docker network inspect backend
```

---

# Pruebas

## Library API

Con la API publicada en el host:

```bash
curl http://localhost:8001/health
```

---

# Flujo de descarga

El flujo general del sistema es:

```text
1. Cliente
   │
   ▼
2. Library API
   │
   ▼
3. Scraping API
   │
   ▼
4. Fuente externa
   │
   ▼
5. Parser
   │
   ▼
6. Información del manga
   │
   ▼
7. PostgreSQL
   │
   ▼
8. RabbitMQ
   │
   ▼
9. Worker
   │
   ▼
10. Descarga
   │
   ▼
11. Almacenamiento
```

---

# Estructura del proyecto

Una posible estructura es:

```text
.
├── scraping/
│   ├── src/
│   │   ├── core/
│   │   ├── factory/
│   │   ├── parsers/
│   │   ├── routes/
│   │   ├── services/
│   │   └── sources/
│   ├── Dockerfile
│   └── requirements.txt
│
├── worker-api/
│   ├── src/
│   │   ├── api/
│   │   ├── worker/
│   │   ├── services/
│   │   └── ...
│   ├── Dockerfile
│   └── package.json
│
├── compose-back/
│   ├── compose.yaml
│   └── .env
│
└── README.md
```

---

# Imágenes Docker

Las imágenes utilizadas por el proyecto son:

```text
brauliio/scraping-api
brauliio/worker-api
```

Durante desarrollo se puede utilizar el tag:

```text
latest
```

Para releases estables se recomienda utilizar versiones explícitas:

```text
scraping-api:1.0.0
worker-api:1.0.0
```

Esto permite realizar rollback a versiones anteriores.

---

# Seguridad

El proyecto intenta mantener los servicios internos aislados de Internet.

Principios utilizados:

* PostgreSQL no necesita acceso a Internet.
* RabbitMQ no necesita acceso a Internet.
* Worker no necesita acceso a Internet.
* Library API no necesita acceso a Internet.
* Scraping API requiere acceso a Internet.
* La red `backend` es interna.
* El scraper utiliza una red adicional para acceder a fuentes externas.
* Las credenciales se almacenan mediante variables de entorno.
* Los servicios internos no necesitan publicar sus puertos al host.

---

# Estado del proyecto

Actualmente el sistema se encuentra en desarrollo.

### Implementado

* [x] API de scraping
* [x] Parsers por fuente
* [x] Library API
* [x] Worker
* [x] PostgreSQL
* [x] RabbitMQ
* [x] Docker
* [x] Docker Compose
* [x] Comunicación mediante redes privadas
* [x] Descarga de manga
* [x] Almacenamiento de imágenes
* [x] API Gateway
* [x] Rate limiting

### Pendiente

* [ ] Observabilidad
* [ ] Métricas
* [ ] Tests automatizados
* [ ] CI/CD
* [ ] Versionado de imágenes Docker
* [ ] Documentación de endpoints