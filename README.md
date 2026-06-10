# TaskFlow — Sistema de Gestión de Tareas

> Proyecto de ejemplo para la materia **Ingeniería de Software I** — UTN  
> Ilustra el uso de GitHub como plataforma de gestión de proyectos de software.

---

## ¿Qué es este proyecto?

**TaskFlow** es un sistema web de gestión de tareas colaborativo. Los equipos pueden crear proyectos, definir tareas, asignarlas a miembros y seguir el progreso mediante un tablero Kanban.

Este repositorio sirve como **modelo de referencia** para que los grupos aprendan a usar GitHub Projects, Issues, Milestones y Pull Requests en el contexto de un proyecto real.

---

## Stack tecnológico

| Capa | Tecnología |
|------|------------|
| Frontend | React + TypeScript + Tailwind CSS |
| Backend | Node.js + Express + TypeScript |
| Base de datos | PostgreSQL + Prisma ORM |
| Autenticación | JWT |
| Testing | Vitest + Playwright |
| CI/CD | GitHub Actions |
| Deploy | Vercel (frontend) + Railway (backend) |

---

## Estructura del proyecto

```
taskflow/
├── frontend/          # Aplicación React
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   └── services/
│   └── package.json
├── backend/           # API REST con Express
│   ├── src/
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── middlewares/
│   │   ├── routes/
│   │   └── prisma/
│   └── package.json
└── .github/
    └── workflows/     # Pipelines de CI/CD
```

---

## Cómo usar este repo como referencia

### Issues

Cada tarea del proyecto está representada como un **Issue** con:
- **Título claro** que describe qué hay que hacer
- **Descripción** con contexto y criterios de aceptación
- **Labels** que indican el tipo (`feature`, `bug`, `tech-debt`) y la capa (`backend`, `frontend`, `testing`)
- **Milestone** asignado al sprint correspondiente
- **Asignado** al integrante responsable

### Milestones (Sprints)

Usamos Milestones para representar sprints de 2 semanas:

| Sprint | Foco | Fechas |
|--------|------|--------|
| Sprint 1 — Setup & Auth | Infraestructura base y autenticación | Jun 17 → Jun 30 |
| Sprint 2 — Core Features | Funcionalidades principales | Jul 1 → Jul 14 |
| Sprint 3 — Polish & Deploy | Tests, UX y deploy | Jul 15 → Jul 31 |

### GitHub Project Board

El proyecto usa un tablero con las siguientes columnas:

- **Backlog** — Issues definidos pero no iniciados
- **In Progress** — En desarrollo activo
- **In Review** — Con PR abierto esperando revisión
- **Done** — Completado y mergeado

Campos custom del tablero:
- **Story Points** — Estimación de esfuerzo (1, 2, 3, 5, 8, 13)
- **Sprint** — Sprint al que pertenece el item
- **Prioridad** — Alta / Media / Baja
- **Tipo** — Feature / Bug / Tech Debt / Design / DevOps / Testing

### Flujo de trabajo con Pull Requests

1. Crear una rama desde `main` con el formato: `feat/nombre-feature` o `fix/nombre-bug`
2. Hacer commits con [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `chore:`, `test:`
3. Abrir un PR que referencie el issue: `Closes #7`
4. Esperar que el CI pase (tests + linting)
5. Solicitar revisión de al menos un compañero
6. Mergear una vez aprobado

---

## Modelo de datos

```
User
  id          UUID
  email       String (único)
  name        String
  password    String (hasheado)
  createdAt   DateTime

Project
  id          UUID
  name        String
  description String
  ownerId     UUID → User
  createdAt   DateTime

Task
  id          UUID
  title       String
  description String
  status      Enum: TODO | IN_PROGRESS | DONE
  projectId   UUID → Project
  assigneeId  UUID → User (opcional)
  dueDate     DateTime (opcional)
  createdAt   DateTime
```

---

## Instalación local

```bash
# Clonar el repo
git clone https://github.com/ISI-ProyectoFinal-2026/RepoEjemplo.git
cd RepoEjemplo

# Backend
cd backend
cp .env.example .env    # completar variables de entorno
npm install
npx prisma migrate dev
npm run dev             # http://localhost:3000

# Frontend (en otra terminal)
cd frontend
npm install
npm run dev             # http://localhost:5173
```

---

## Variables de entorno

```env
# backend/.env.example
DATABASE_URL=postgresql://user:password@localhost:5432/taskflow
JWT_SECRET=tu_secreto_seguro
PORT=3000
EMAIL_ENABLED=false
```

---

## Convenciones del equipo

- **Ramas:** `feat/`, `fix/`, `chore/`, `test/` + descripción en kebab-case
- **Commits:** Conventional Commits (`feat: add login endpoint`)
- **PRs:** Un PR por issue, título igual al issue, referenciar con `Closes #N`
- **Code review:** Mínimo 1 aprobación antes de mergear a `main`
- **Tests:** Todo código nuevo debe tener tests antes de hacer merge

---

## Recursos

- [GitHub Projects — Documentación oficial](https://docs.github.com/en/issues/planning-and-tracking-with-projects)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Prisma ORM](https://www.prisma.io/docs)
- [Playwright Testing](https://playwright.dev/)
