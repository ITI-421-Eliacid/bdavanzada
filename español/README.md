# API de Inventario de Profesionales (GraphQL + MongoDB)

Servicio backend construido con Express, Apollo Server (GraphQL) y MongoDB (Mongoose) para gestionar empleadores, profesionales, vacantes laborales, postulaciones y un catálogo de profesiones.

## Stack Tecnológico
- Node.js + Express
- Apollo Server (GraphQL)
- MongoDB + Mongoose

## Requisitos Previos
- Node.js 18+
- MongoDB ejecutándose localmente o URI de MongoDB

## Configuración Rápida
1. Copiar el ejemplo de variables de entorno:
   ```bash
   cp .env.example .env
   ```
2. Instalar dependencias:
   ```bash
   npm install
   ```
3. Ejecutar en desarrollo:
   ```bash
   npm run dev
   ```

El servidor estará disponible en: `http://localhost:4000/graphql`

## Variables de entorno
- `MONGO_URI`: Cadena de conexión MongoDB. Por defecto: `mongodb://localhost:27017/professionalsDB`
- `PORT`: Puerto de la API. Por defecto: `4000`

## Guía Detallada de Implementación

### Reporte 1: Lista de Empleadores
```graphql
query GetEmployers {
  getEmployers {
    id
    identification
    name
    jobs_offered
    type
    canton
  }
}
```

### Reporte 2: Profesional por Identificación
```graphql
query GetProfessionalByIdentification($identification: String!) {
  getProfessionalByIdentification(identification: $identification) {
    id
    identification
    name
    professions
    canton
    gender
  }
}
```

### Reporte 3: Inventario de Vacantes
```graphql
query GetVacancies {
  getVacancies {
    id
    title
    description
    employer_id
    area
    canton
  }
}
```

### Reporte 4: Postulantes por Área
```graphql
query GetApplicantsByArea($area: String!) {
  getApplicantsByArea(area: $area) {
    id
    identification
    name
    professions
    canton
    gender
  }
}
```

### Reporte 5: Conteo por Área
```graphql
query GetProfessionalsCountByArea {
  getProfessionalsCountByArea {
    area
    count
    percentage
  }
}
```

### Reporte 6: Conteo por Género
```graphql
query GetProfessionalsCountByGender {
  getProfessionalsCountByGender {
    male
    female
    other
    total
  }
}
```

## Estructura del proyecto
- `src/index.js`: Punto de entrada de la aplicación
- `config/db.js`: Conexión a la base de datos
- `schemas/typeDefs.js`: Esquema GraphQL
- `resolvers/resolvers.js`: Lógica de negocio
- `models/`: Modelos Mongoose

## Características destacadas
- Catálogo de profesiones para validación
- Límite de 3 postulaciones por mes por profesional
- Validación de referencias entre colecciones

## Licencia
ISC
