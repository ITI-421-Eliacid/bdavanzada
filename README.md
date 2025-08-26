# Professionals Inventory API (GraphQL + MongoDB)

Backend service built with Express, Apollo Server (GraphQL), and MongoDB (Mongoose) to manage employers, professionals, job vacancies, applications, and a professions catalog.

## Stack
- Node.js + Express
- Apollo Server (GraphQL)
- MongoDB + Mongoose

## Prerequisites
- Node.js 18+
- MongoDB running locally or a MongoDB URI

## Quick Setup
1. Copy the environment example and adjust values:
   ```bash
   cp .env.example .env
   # On Windows PowerShell
   # Copy-Item .env.example .env
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run in development:
   ```bash
   npm run dev
   ```
   or production:
   ```bash
   npm start
   ```

Server will be available at:
- GraphQL: `http://localhost:4000/graphql`

## Environment variables
- `MONGO_URI` (required): MongoDB connection string. Default: `mongodb://localhost:27017/professionalsDB`.
- `PORT` (optional): API port. Default: `4000`.

## Detailed Implementation Guide

### Report 1: Employers List (Identification, Name, Jobs Offered)

**Query:**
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

**Steps to execute:**
1. Start the server: `npm run dev`
2. Open GraphQL Playground: `http://localhost:4000/graphql`
3. First, create some employers using the seed data or mutations
4. Execute the query above
5. Expected output: List of all employers with their identification, name, and jobs offered

### Report 2: Specific Professional by Parameter (Identification, Name, Professions)

**Query by ID:**
```graphql
query GetProfessional($id: ID!) {
  getProfessional(id: $id) {
    id
    identification
    name
    professions
    canton
    gender
  }
}
```

**Query by Identification (New Feature):**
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

**Steps to execute:**
1. Use either query with appropriate variables
2. For ID query: `{"id": "PROFESSIONAL_MONGODB_ID"}`
3. For identification query: `{"identification": "123456789"}`
4. Expected output: Single professional with identification, name, and professions

### Report 3: Job Vacancies Inventory

**Query:**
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

**Steps to execute:**
1. Execute the query in GraphQL Playground
2. Expected output: Complete list of all job vacancies with details

### Report 4: Applicants by Area

**Query:**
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

**Variables:**
```json
{"area": "Ingeniería de Software"}
```

**Steps to execute:**
1. Use a valid area from your profession catalog
2. Execute with the area variable
3. Expected output: Professionals who have actually applied to jobs in that area

### Report 5: Professional Count and Percentage by Area

**Query:**
```graphql
query GetProfessionalsCountByArea {
  getProfessionalsCountByArea {
    area
    count
    percentage
  }
}
```

**Steps to execute:**
1. Execute the query (no variables needed)
2. Expected output: Statistics showing count and percentage of professionals per area

### Report 6: Professional Count by Gender

**Query:**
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

**Steps to execute:**
1. Execute the query (no variables needed)
2. Expected output: Count of professionals by gender including 'other' category

## Project structure
- `src/index.js`: App bootstrap (Express + Apollo Server)
- `config/db.js`: Database connection using `MONGO_URI`
- `schemas/typeDefs.js`: GraphQL schema (types, queries, mutations)
- `resolvers/resolvers.js`: GraphQL resolvers (business logic)
- `models/`: Mongoose models (Employer, Professional, JobVacancy, Application, Profession)

## Data model highlights
- Catalog of professions (`Profession`) used to validate `Professional.professions` and `JobVacancy.area`.
- Applications limited to 3 per month per professional (enforced in resolver).

## Useful queries/mutations
See example files in the repository root:
- `graphql-examples.txt`
- `graphql-examples-new.txt`
- `graphql-examples-apollo.txt`

Typical flow:
1. Create professions (catalog): `createProfession` or `bulkCreateProfessions`.
2. Create employers and professionals: `createEmployer`, `bulkCreateEmployers`, `createProfessional`, `bulkCreateProfessionals`.
3. Create job vacancies: `createJobVacancy`, `bulkCreateJobVacancies` (area validated against catalog).
4. Create applications: `createApplication` (enforces 3-per-month limit).
5. Reports:
   - Employers list: `getEmployers`
   - Specific professional: `getProfessional(id)`
   - Vacancies inventory: `getVacancies`
   - Applicants by area: `getApplicantsByArea(area)`
   - Professionals count by area: `getProfessionalsCountByArea`
   - Professionals count by gender: `getProfessionalsCountByGender`

## Notes and recommendations
- Canton is modeled as an enum in GraphQL; ensure stored values in MongoDB match the enum names used in the schema.
- Currently, relations are stored as strings (e.g., `employer_id`, `professional_id`); consider `ObjectId` with `ref` for stronger integrity and `populate()` if needed.
- Add validation for referenced IDs when creating vacancies/applications (planned in upcoming changes).

## License
ISC
