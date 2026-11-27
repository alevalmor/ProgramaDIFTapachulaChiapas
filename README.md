# Programa DIF Tapachula, Chiapas

Sistema del área médica del DIF Tapachula: 4 microservicios Spring Boot y un frontend React (Vite).

| Módulo | Carpeta | Puerto | Base de datos |
|---|---|---|---|
| Medico-Service (login, médicos, usuarios) | `Medico-Service/Medico-Service` | 8081 | `medicos_db` |
| Paciente-Service | `Paciente-Service/Paciente-Service` | 8082 | `pacientes_db` |
| Citas-Service | `Citas-Servies/Citas-Service` | 8083 | `citas_db` |
| Clinica-Service (expedientes, consultas, recetas) | `Clinica-Expediente-Service/Clinica-Service` | 8084 | `clinica_db` |
| Frontend | `dif-tapachula` | 5173 | — |

## Requisitos

- Java 17 o superior
- Maven 3.9+ (o usar el `mvnw` incluido en cada servicio)
- PostgreSQL (probado con la versión 18) en `localhost:5432`
- Node.js 20 o superior

## 1. Base de datos

Crear las 4 bases de datos vacías:

```sql
CREATE DATABASE medicos_db;
CREATE DATABASE pacientes_db;
CREATE DATABASE citas_db;
CREATE DATABASE clinica_db;
```

Las tablas se crean solas al arrancar cada servicio (`spring.jpa.hibernate.ddl-auto=update`).

En cada `src/main/resources/application.properties` revisar que
`spring.datasource.username` y `spring.datasource.password` coincidan con tu usuario de PostgreSQL.

## 2. Microservicios

Arrancar los 4, cada uno en su propia terminal (Medico-Service primero):

```bash
cd Medico-Service/Medico-Service && ./mvnw spring-boot:run
cd Paciente-Service/Paciente-Service && ./mvnw spring-boot:run
cd Citas-Servies/Citas-Service && ./mvnw spring-boot:run
cd Clinica-Expediente-Service/Clinica-Service && ./mvnw spring-boot:run
```

En Windows usar `mvnw.cmd` en lugar de `./mvnw`.

## 3. Frontend

```bash
cd dif-tapachula
npm install
npm run dev
```

Abrir http://localhost:5173.

## Usuarios

El login usa la tabla `usuarios` de `medicos_db` (roles: `R` recepción, `M` médico, `E` enfermería).
Las contraseñas se guardan con BCrypt, así que los usuarios se deben dar de alta con la contraseña ya cifrada.
