# Primer Empleo TI · Job-matching platform for junior developers

> 🇪🇸 Plataforma web que conecta a estudiantes de últimos semestres y recién graduados de software en Medellín con vacantes de práctica y nivel junior. Calcula la compatibilidad por habilidades y le muestra al candidato **qué le falta** para cada vacante. Documentación técnica en español en [`docs/`](docs/).

**🔗 Live demo:** https://mi-primer-empleo-ti.vercel.app

### Try it with a demo account

| Role | Email | Password | What to try |
|---|---|---|---|
| **Candidate** | `laura.gomez@demo.example` | `Prueba1234*` | Search roles ranked by compatibility, open one to see the skill gap ("lo que te falta"), apply and track your applications |
| **Company** | `talento@andinacodigo.example` | `Prueba1234*` | Review applicants sorted by compatibility, move them through the hiring pipeline, publish or edit a role |

> These accounts are shared and their data may be reset at any time. Please don't change their passwords. The first request can take ~10 s while the backend wakes up.

<!-- TODO: add a 20–30 s GIF here: docs/img/demo.gif -->

## The problem

Junior job postings often ask for experience that new graduates don't have, while the tech sector reports a shortage of developers. Existing platforms tell candidates *"these jobs match you"*. This one tells them **"this is what you're missing to match"**, and only lists internship and junior roles they can actually reach.

Aligned with UN Sustainable Development Goal 8 (targets 8.6 and 8.b).

## Features

| Role | What they can do |
|---|---|
| **Candidate** | Sign up, manage skills and levels, search open roles ranked by compatibility, see the skill gap for each role, apply, track application status |
| **Company** | Register, publish and edit roles with required/nice-to-have skills, review applicants sorted by compatibility, move them through the hiring pipeline |
| **Admin** | Verify companies (only verified companies can publish), manage the skills catalog |

**Compatibility score:** for each skill in a role, `min(1, candidateLevel / requiredLevel)`, weighted ×2 if required and ×1 if nice-to-have. Calculated with integer arithmetic in the domain layer so the result is exact, and stored when the candidate applies.

## Tech stack

| Layer | Technologies |
|---|---|
| Backend | Java 21, Spring Boot 3.5, Spring Security (stateless JWT, BCrypt), Spring Data JPA, MapStruct, Bean Validation, springdoc/OpenAPI |
| Frontend | React 19, TypeScript, Vite, React Router, TanStack Query, react-hook-form + zod, CSS Modules |
| Database | PostgreSQL on Supabase (used only as a database over JDBC), schema versioned with Flyway |
| Testing | JUnit 5, Mockito, `@WebMvcTest` (280+ tests), Postman collection with automated assertions (Newman) |
| DevOps | Docker, docker-compose, Vercel (backend and frontend as containers under one domain), Vercel Firewall rate limiting |

## Architecture

The backend follows **hexagonal architecture (ports & adapters)**. The domain has no Spring or JPA annotations; controllers only talk to input ports and always return DTOs.

```mermaid
flowchart LR
  UI[React SPA] -->|HTTPS /api| WEB
  subgraph Backend [Spring Boot]
    WEB[adapter/in/web<br/>REST controllers + DTOs] --> IN[port/in<br/>use cases]
    IN --> SVC[application/service]
    SVC --> DOM[domain<br/>models + business rules]
    SVC --> OUT[port/out]
    OUT --> PER[adapter/out/persistence<br/>JPA entities + repositories]
  end
  PER -->|JDBC| DB[(PostgreSQL<br/>Supabase)]
```

```
backend/src/main/java/com/primerempleo
├── domain/          # models, business rules, CalculadoraCompatibilidad
├── application/
│   ├── port/in/     # use case interfaces
│   ├── port/out/    # persistence interfaces
│   └── service/     # use case implementations
└── infrastructure/
    ├── adapter/in/web/           # REST controllers, DTOs (records), mappers
    ├── adapter/out/persistence/  # JPA entities, Spring Data repositories
    ├── security/                 # SecurityConfig, JwtService, JwtAuthFilter
    └── config/                   # CORS, global error handling
```

## Security highlights

- Stateless JWT authentication; authorization by role (`@PreAuthorize`) and resource ownership checked inside the use case.
- Login returns the same 401 for an unknown email and a wrong password, and hashes the password in both cases, so neither the message nor the response time reveals which accounts exist.
- Rate limiting on authentication routes (10 requests / 60 s per IP) with Vercel Firewall.
- Strict Content-Security-Policy and security headers on the frontend.
- No secrets in the repo: the initial admin is created at startup from environment variables.

## Run it locally

Requirements: Docker, or Java 21 + Node.js.

```bash
cp .env.example .env            # fill in your own values
docker compose up --build       # frontend: http://localhost:5173 · API: http://localhost:8080
```

Without Docker:

```bash
cd backend && ./mvnw spring-boot:run
cd frontend && npm install && npm run dev
```

- API docs (Swagger UI): `http://localhost:8080/api/docs/swagger-ui.html`
- Tests: `cd backend && ./mvnw test`
- Postman collection and environments: [`postman/`](postman/)

## Engineering workflow

- One branch per feature and a reviewed pull request for every change (40+ PRs), with conventional commits.
- API contract defined before implementation ([`docs/contrato-api.md`](docs/contrato-api.md)).
- Technical decisions logged with their reasoning in [`CONTEXT.md`](CONTEXT.md).
- AI-assisted development with Claude Code, guided by project rules in [`CLAUDE.md`](CLAUDE.md) and custom read-only review agents for architecture and security ([`.claude/`](.claude/)).

## Author

Final-semester project for Software Engineering, designed and built end to end by:

- **Johan Hernández**: [GitHub](https://github.com/JohanHer03) · [LinkedIn](https://www.linkedin.com/in/johanher)
