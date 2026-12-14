# Student System · Sistema de Alunos

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![MUI](https://img.shields.io/badge/MUI-007FFF?style=flat-square&logo=mui&logoColor=white) ![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)

[English](#english) · [Português](#português)

## English

Full-stack project for managing and listing students: a REST API in Spring Boot and a React front-end, in a single repository.

### Features

- Login screen backed by the API.
- Student list in an interactive table (MUI DataGrid).
- Live search by name.
- Pagination.
- Top bar with logout.

### Tech stack

- Front-end (`/frontend`): React, Material UI (MUI), MUI DataGrid
- Back-end (`/backend`): Java 21, Spring Boot, Maven

```text
sistema-alunos/
├── backend/    # Spring Boot API
├── frontend/   # React app
└── README.md
```

### Running

Requirements: Node.js and a JDK.

1. Back-end (start it first, the front-end depends on it):
   ```bash
   cd backend
   ./mvnw spring-boot:run
   ```
   Or open `backend` in IntelliJ IDEA and run the main class. The API runs on `http://localhost:8080`.
2. Front-end, in another terminal:
   ```bash
   cd frontend
   npm install
   npm start
   ```
   The app opens at `http://localhost:3000`.

## Português

Projeto full-stack para gerenciar e listar alunos: uma API REST em Spring Boot e um front-end em React, no mesmo repositório.

### Funcionalidades

- Tela de login integrada com a API.
- Lista de alunos em tabela interativa (MUI DataGrid).
- Busca por nome em tempo real.
- Paginação.
- Barra superior com logout.

### Tecnologias

- Front-end (`/frontend`): React, Material UI (MUI), MUI DataGrid
- Back-end (`/backend`): Java 21, Spring Boot, Maven

```text
sistema-alunos/
├── backend/    # API Spring Boot
├── frontend/   # App React
└── README.md
```

### Como rodar

Pré-requisitos: Node.js e um JDK.

1. Back-end (suba primeiro, o front-end depende dele):
   ```bash
   cd backend
   ./mvnw spring-boot:run
   ```
   Ou abra a pasta `backend` no IntelliJ IDEA e rode a classe principal. A API sobe em `http://localhost:8080`.
2. Front-end, em outro terminal:
   ```bash
   cd frontend
   npm install
   npm start
   ```
   O app abre em `http://localhost:3000`.
