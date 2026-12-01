# Laboratorios de Cloud Computing

![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Serverless](https://img.shields.io/badge/Serverless_Framework-FD5750?logo=serverless&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)

Laboratorios del curso **Cloud Computing** (UTEC, 2025). Están ordenados en el orden en que se
avanzó en el curso: infraestructura como código, contenedores y APIs REST, ingesta de datos y
arquitecturas serverless en AWS.

## 01 · Infraestructura

| Lab | Descripción | Tecnologías |
|-----|-------------|-------------|
| [webplantilla](01-infraestructura/webplantilla) | Plantilla de sitio web estático desplegada en una VM | HTML, CSS, JavaScript |
| [websimple](01-infraestructura/websimple) | Web estática en contenedor Apache | Docker, httpd |
| [cloudformation-ec2-2webs](01-infraestructura/cloudformation-ec2-2webs) | VM con dos sitios web y security group creada con una plantilla | AWS CloudFormation, EC2 |
| [cdk-crear-ec2](01-infraestructura/cdk-crear-ec2) | Creación de una instancia EC2 desde código | AWS CDK (Python) |

## 02 · Contenedores y APIs

| Lab | Descripción | Tecnologías |
|-----|-------------|-------------|
| [api-node](02-contenedores-y-apis/api-node) | API REST de estudiantes | Node.js, Express |
| [api-students](02-contenedores-y-apis/api-students) | API REST de estudiantes con base de datos | Python, Flask, SQLite, Docker |
| [multi-contenedor](02-contenedores-y-apis/multi-contenedor) | API y webs levantadas juntas con Compose | Docker Compose |
| [catalogo-openapi](02-contenedores-y-apis/catalogo-openapi) | Documentación de APIs | OpenAPI / Swagger |
| [api-employees-cors](02-contenedores-y-apis/api-employees-cors) | API de empleados con CORS habilitado | FastAPI, MySQL, Docker |
| [web-employees](02-contenedores-y-apis/web-employees) | Frontend que consume la API de empleados | HTML, JavaScript, Docker |
| [api-fruits-mongodb](02-contenedores-y-apis/api-fruits-mongodb) | API REST sobre una base NoSQL | Flask, MongoDB, Docker |

## 03 · Ingesta de datos

| Lab | Descripción | Tecnologías |
|-----|-------------|-------------|
| [ingesta01](03-ingesta-de-datos/ingesta01) · [02](03-ingesta-de-datos/ingesta02) · [03](03-ingesta-de-datos/ingesta03) | Contenedores que extraen datos (CSV / JSON) y los cargan a un data lake | Python, boto3, Amazon S3, Docker |
| [orquestador-ingesta](03-ingesta-de-datos/orquestador-ingesta) | Script que ejecuta todas las ingestas en secuencia | Bash, Python |

## 04 · Serverless

| Lab | Descripción | Tecnologías |
|-----|-------------|-------------|
| [listar-buckets-s3](04-serverless/listar-buckets-s3) | Funciones que listan buckets y objetos | AWS Lambda, S3 |
| [api-alumnos-dynamodb](04-serverless/api-alumnos-dynamodb) | API CRUD de alumnos | Lambda, API Gateway, DynamoDB |
| [api-pelicula](04-serverless/api-pelicula) | API de películas con tabla creada por IaC | Lambda, DynamoDB |
| [api-web-scraping](04-serverless/api-web-scraping) | Scraper que guarda una tabla web en la base de datos | BeautifulSoup, Lambda, DynamoDB |
| [api-usuarios-auth](04-serverless/api-usuarios-auth) | Registro, login y validación de tokens de acceso | Lambda, DynamoDB |
| [generador-diagramas](04-serverless/generador-diagramas) | API que genera diagramas de arquitectura | Lambda, Diagrams, Graphviz |
| [generador-diagramas-er](04-serverless/generador-diagramas-er) | API que genera diagramas entidad-relación a partir de JSON | Lambda, ERAlchemy |
| [api-vision-rekognition](04-serverless/api-vision-rekognition) | Detección de etiquetas en imágenes | Amazon Rekognition, S3, Lambda |
| [api-alumnos-rds](04-serverless/api-alumnos-rds) | API sobre una base relacional, con credenciales en Parameter Store | Lambda, RDS MySQL, SSM |

## Despliegue

Los labs serverless se despliegan con [Serverless Framework](https://www.serverless.com/):

```bash
cd 04-serverless/api-alumnos-dynamodb
sls deploy
```

Los labs con contenedores se levantan con `docker build` / `docker compose up`.

---

> Este repositorio reúne los repos individuales de cada laboratorio. Se conservó el historial de commits original.
