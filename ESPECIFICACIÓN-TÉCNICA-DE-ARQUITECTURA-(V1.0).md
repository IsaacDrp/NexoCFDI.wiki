# 1. DESCRIPCIÓN DEL SISTEMA
--------------------------
NexoCFDI es una solución de automatización contable para Personas Físicas en
México. Su función principal es interceptar comprobantes fiscales (CFDI 4.0)
desde el correo electrónico, procesarlos determinísticamente y clasificarlos 
mediante un motor híbrido (Reglas + IA) para generar reportes mensuales.

# 2. STACK TECNOLÓGICO (THE STACK)
-------------------------------
- Backend: Java 21 (LTS) / Spring Boot 4.x.x
- Frontend: Angular 17+ (Componentes Standalone)
- Base de Datos: PostgreSQL 16 (Relacional)
- Almacenamiento: MinIO (S3 Compatible - On-premise/Docker)
- Containerización: Docker & Docker Compose
- Autenticación: OAuth2 (Google/Microsoft Graph API)
- Procesamiento XML: Jackson Dataformat XML

# 3. PATRÓN DE ARQUITECTURA (BACKEND)
-----------------------------------
Se implementa una "Clean Architecture" simplificada por capas:

- Capa de Controladores (REST API): Gestión de peticiones del frontend.
- Capa de Servicio (Business Logic): Orquestación de procesos y reglas.
- Capa de Dominio (Entities): Modelado del negocio y persistencia JPA.
- Capa de Infraestructura (Integraciones): Conectores externos (S3, Email, IA).

# 4. ESQUEMA DE DATOS Y FLUJO (DATA PIPELINE)
-------------------------------------------
1. INGESTA: El sistema escanea vía IMAP/OAuth2 el correo del usuario.
2. PERSISTENCIA BINARIA: Los archivos .xml y .pdf se suben a MinIO.
   Bucket: /facturas/YYYY/MM/RFC_RECEPTOR/
3. PARSEO: Se extraen nodos del XML (UUID, RFC, Conceptos, Impuestos).
4. CLASIFICACIÓN:
   a) Consulta en DB local por RFC Emisor (Caché de reglas).
   b) Si no existe, se envía prompt mínimo a LLM (IA).
   c) Se guarda el resultado en DB para futuras ocurrencias.
5. SALIDA: Consolidación de datos en tablas y exportación a Excel/CSV.

# 5. INFRAESTRUCTURA (DOCKER SERVICES)
------------------------------------
- nexo-api: El core en Spring Boot (Puerto 8080).
- nexo-db: Instancia de Postgres (Puerto 5432).
- nexo-s3: Instancia de MinIO (Puertos 9000/9001).
- nexo-web: Servidor Nginx con el build de Angular (Puerto 80).

# 6. DEPENDENCIAS CRÍTICAS (MAVEN)
--------------------------------
- spring-boot-starter-mail (Conexión correo)
- spring-boot-starter-oauth2-client (Seguridad API)
- spring-boot-starter-data-jpa (Persistencia)
- aws-java-sdk-s3 (Comunicación con MinIO)
- jackson-dataformat-xml (Lectura CFDI)
- lombok (Reducción de código boilerplate)

# 7. CONSIDERACIONES TÉCNICAS
---------------------------
- Escalamiento: El procesamiento de correos se ejecuta en Virtual Threads.
- Privacidad: Ningún XML completo sale del servidor hacia la IA; solo 
  se envían fragmentos de texto (Concepto y Emisor).
