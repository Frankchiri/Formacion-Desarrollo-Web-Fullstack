# STATE.md — Ruta Maestra Full Stack y Control de Avance

> **Única Fuente de Verdad (*Single Source of Truth*):** Tu guía completa de 32 semanas con enlaces directos a cada plataforma/curso y el control vivo de tu progreso (minuto/lección exacta, suscripciones, hitos y radar de puntos débiles).
> - **Rutina diaria (`4 h/día` Lun–Vie = `20 h/sem` + extra opcional fin de semana):** **`2 h` estudio activo** (video en español + VS Code abierto escribiendo a mano) + **`2 h` práctica deliberada** (video cerrado).
> - **Reglas pedagógicas y técnicas:** [`./RULES.md`](./RULES.md) · **Práctica activa y rúbricas:** [`./TASK.md`](./TASK.md) · **Detalle de los 3 Hitos:** [`./PROJECT.md`](./PROJECT.md).

---

## 1. Posición Actual (Snapshot)

- **Última actualización:** `2026-12-21`
- **Bloque activo:** **Bloque 1 (Semanas 1–3)** — *Maquetación Avanzada, Arquitectura CSS/Tailwind y Git Profesional*
- **Semana en curso:** `Semana 1 / 32`
- **Curso en curso:** `B1-C1` — **Soy Dalto** · *Curso de HTML y CSS desde CERO (Completo)* (`ELSm-G201Ls`)
- **Punto exacto del curso:** **`06:00:00 / 24:01:02`** (`25%`) — [Retomar en YouTube (hora 6)](https://www.youtube.com/watch?v=ELSm-G201Ls&t=21600s)
- **Práctica activa asignada:** `T-B1-01` (*Landing de Conferencia Técnica en HTML5 Semántico, Formularios Nativos, BEM y Flexbox*) → ver [`./TASK.md`](./TASK.md)
- **Próximo hito de portafolio:** **Hito 1** (Fin de Semana 8 — App Web en TypeScript Puro + Vite + Tailwind)

---

## 2. Plataformas, Enlaces Oficiales y Suscripciones

Activa cada suscripción únicamente en la semana indicada.

| Plataforma / Servicio | Enlaces oficiales | Rol en tu formación | Estado actual / Costo | Notas / Acción pendiente |
|---|---|---|---|---|
| **Lexpin Online** *(Bootcamp mensual)* | — | Base inicial (Internet/HTTP + Bash) | 🟡 **Baja pendiente** *(Mes 1 pagado)* | Cancelar renovación antes del Mes 2. |
| **Soy Dalto (`@soydalto`)** | [Canal YouTube](https://www.youtube.com/@soydalto) | Solo 2 cursos seleccionados: *HTML/CSS (2024)* y *Docker (nov. 2026)* | ✅ **Activo** · Semana 1 (**Gratis · \$0**) | Prohibida su trilogía JS 2020–2021. |
| **JSCamp — Midudev** | [Plataforma](https://www.jscamp.dev) · [Índice](https://www.jscamp.dev/#bootcamp-content) · [Repo](https://github.com/midudev/jscamp) | Refuerzo práctico (`305+ clases`): DOM/XSS, `Zod`, seguridad Node, Playwright E2E, CI/CD | ✅ **Activo** · Semana 1 (**Gratis · \$0**) | Disponible desde Bloque 2. |
| **DevTalles PRO** *(Fernando Herrera)* | [Plataforma](https://cursos.devtalles.com) · [PRO](https://cursos.devtalles.com/pages/devtalles-pro) | Columna vertebral práctica (Git, JS, TS, Tailwind, React, Next, SQL, Node, Nest, Testing, Clean Arch) | ⬜ **Activar Semana 2** (**\$198/año** o **\$18/mes**) | Ignorar siempre cursos con prefijo `Legacy -`. |
| **Codely Pro Standard** | [Plataforma](https://codely.com) · [Catálogo](https://codely.com/cursos) · [Precios](https://codely.com/precios) | Capa Mid/Senior (CSS Arch, TS Avanzado, Testing UI, TDD, Hexagonal, DDD, Redis/RabbitMQ, CI/CD, Observabilidad, IA) | ⬜ **Activar Semana 2** *(o Sem. 7)* (**299 €/año** o **19 €/mes** Lite) | — |
| **Asesor Senior 1:1 (Code Review)** | [MentorCruise](https://mentorcruise.com) *(ES)* · [`+DevTalles`](https://cursos.devtalles.com/courses/mas-DevTalles) · [JSCamp](https://www.jscamp.dev) | Auditoría de PRs en GitHub y simulacros de entrevista técnica | ⬜ **Por agendar** | Agendar 1–2 sesiones al cierre de Hitos 1, 2 y 3 (y prácticas clave). |

---

## 3. Mapa y Tablero Maestro de Cursos (32 Semanas)

```mermaid
flowchart LR
    B1["Semanas 1-3: HTML/CSS, Tailwind y Git"] --> B2["Semanas 4-8: JS Moderno y TypeScript Avanzado"]
    B2 --> B3["Semanas 9-17: React TS, Estado, Testing UI, Hexagonal Front y Next.js"]
    B3 --> B4["Semanas 18-20: Modelado SQL y PostgreSQL"]
    B4 --> B5["Semanas 21-28: Node, Seguridad, NestJS, Microservicios, DDD y Testing E2E"]
    B5 --> B6["Semanas 29-32: Docker VPS HTTPS, CI/CD, Observabilidad, IA Guardrails y Proyecto Final"]
```

**Leyenda:** `✅ Completado` · `🟡 En curso` · `⬜ Pendiente` · `⏭️ Opcional`

### Bloque 1 (Semanas 1–3 · `~60–70 h`) — Maquetación Avanzada, Arquitectura CSS/Tailwind y Git Profesional

| ID | Sem. | Curso (enlace directo) | Plataforma | Estado | Avance | Notas / Recursos extra | Fin |
|---|---|---|---|---|---|---|---|
| `B1-C1` | S1–S2 | [HTML y CSS desde CERO (2024, `24h 01m`)](https://www.youtube.com/watch?v=ELSm-G201Ls&t=21600s) | Soy Dalto (Gratis) | 🟡 En curso | `06:00:00 / 24:01:02` | Abre en hora 6; saltar `19:31:07–20:09:16` (hosting); no usar `role="slider"` | — |
| `B1-C1b` | S1–S2 | Suplemento: `<svg>` inline, sprites y accesibilidad (`~1–2 h`) | EDteam / YouTube (Gratis) | ⬜ Pendiente | `0 / 3` | (1) [Mód. 1 gratis EDteam](https://ed.team/cursos/svg) *(clases `1.1–1.7`; no pagar)* · (2) [ManzDev: Sprites SVG](https://www.youtube.com/watch?v=cQIlwKSAyAc) *(bonus: [Better SVG en VS Code](https://www.youtube.com/watch?v=ncSpd8z6vNU))* · (3) [RoadWeb: HTML y ARIA (A11y)](https://www.youtube.com/watch?v=SRBDUv1G1qU) *(aplicar `aria-hidden="true"`, `focusable="false"`, `role="img"`, `<title>` en `T-B1-01`)* | — |
| `B1-C2` | S1–S2 | [Visual Studio Code: Mejora tu velocidad (`51 lecc.`)](https://cursos.devtalles.com/courses/visual-studio-code) | DevTalles (Gratis) | ⬜ Pendiente | `0 / 51` | Alt. gratis Soy Dalto (`2h 20m`): [YouTube](https://www.youtube.com/watch?v=TbzrOz8HbFM) | — |
| `B1-C3` | S2 | [TailwindCSS: Para desarrolladores (`51 lecc.`)](https://cursos.devtalles.com/courses/tailwindcss-para-desarrolladores) | DevTalles | ⬜ Pendiente | `0 / 51` | — | — |
| `B1-C4` | S2 | [Tailwind CSS: Arquitectura y buenas prácticas](https://codely.com/cursos/tailwind-css-arquitectura-y-buenas-practicas-7a1l) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B1-C5` | S2 | [Buenas prácticas con CSS: Colores (`oklch`)](https://codely.com/cursos/buenas-practicas-con-css-colores-wuzn) | Codely | ⬜ Pendiente | `0%` | Contraste accesible | — |
| `B1-C6` | S2 | [Light & Dark Themes Accesibles](https://codely.com/cursos/light-dark-themes-accesibles-0yci) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B1-C7` | S3 | [GIT+GitHub desde Cero (`132 lecc.`, vigente)](https://cursos.devtalles.com/courses/git-github-control-versiones-desde-cero) | DevTalles | ⬜ Pendiente | `0 / 132` | Ramas, conflictos, `stash`, `rebase`, `cherry-pick`, `revert`, tags, SSH, PRs; *no Legacy 119* | — |

### Bloque 2 (Semanas 4–8 · `~100–115 h`) — JavaScript Moderno y TypeScript Avanzado

| ID | Sem. | Curso (enlace directo) | Plataforma | Estado | Avance | Notas / Recursos extra | Fin |
|---|---|---|---|---|---|---|---|
| `B2-C1` | S4–S6 | [JavaScript Moderno (`229 lecc.`)](https://cursos.devtalles.com/courses/javascript-moderno) | DevTalles | ⬜ Pendiente | `0 / 229` | `'use strict'`, ES Modules, Vite, Event Loop, asincronía, DOM | — |
| `B2-C2` | S4–S6 | [Módulo 03: JavaScript (`28 clases` + exámenes)](https://www.jscamp.dev/javascript/introduccion-a-javascript) | JSCamp (Gratis) | ⬜ Pendiente | `0 / 28` | Delegación de eventos, `Optional Chaining`, `fetch`, anti-XSS, Web Components | — |
| `B2-C3` | S4–S6 | [Calidad de código JS/TS con ESLint](https://codely.com/cursos/garantiza-la-calidad-de-codigo-en-javascript-y-typescript-con-eslint-7ym8) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B2-C4` | S7–S8 | [TypeScript Moderno (`45 lecc.` + 50 scripts)](https://cursos.devtalles.com/courses/typescript-moderno) | DevTalles | ⬜ Pendiente | `0 / 45` | *No usar Legacy de 115 lecc.* | — |
| `B2-C5` | S7–S8 | [Módulo 08: TypeScript (`18 clases` + exámenes)](https://www.jscamp.dev/typescript/que-es-typescript) | JSCamp (Gratis) | ⬜ Pendiente | `0 / 18` | — | — |
| `B2-C6` | S7–S8 | [De JavaScript a TypeScript](https://codely.com/cursos/de-javascript-a-typescript-nowm) | Codely | ⬜ Pendiente | `0%` | Trilogía TS (1/3) | — |
| `B2-C7` | S7–S8 | [TypeScript Avanzado: Más allá de `any`](https://codely.com/cursos/typescript-avanzado-mas-alla-de-any-reg5) | Codely | ⬜ Pendiente | `0%` | Trilogía TS (2/3) — genéricos, *narrowing*, `satisfies`, Utility Types | — |
| `B2-C8` | S7–S8 | [TypeScript Avanzado: Mejora tu DX](https://codely.com/cursos/typescript-avanzado-mejora-tu-developer-experience-p7en) | Codely | ⬜ Pendiente | `0%` | Trilogía TS (3/3) | — |

### Bloque 3 (Semanas 9–17 · `~180–200 h`) — React TS, Estado, Testing UI, Hexagonal Frontend y Next.js

| ID | Sem. | Curso (enlace directo) | Plataforma | Estado | Avance | Notas / Recursos extra | Fin |
|---|---|---|---|---|---|---|---|
| `B3-C1` | S9–S12 | [React: de cero a experto en TS (`452 lecc.`)](https://cursos.devtalles.com/courses/react-de-cero) | DevTalles | ⬜ Pendiente | `0 / 452` | 100% TS; *evitar Legacy 520 o v16/17* | — |
| `B3-C2` | S9–S12 | [TanStack Query: estado asíncrono (`83 lecc.`)](https://cursos.devtalles.com/courses/tanstack-query) | DevTalles (Gratis) | ⬜ Pendiente | `0 / 83` | — | — |
| `B3-C3` | S9–S12 | [Zustand: Gestor de estado (`78 lecc.`)](https://cursos.devtalles.com/courses/zustand-gestor-de-estado-para-react) | DevTalles | ⬜ Pendiente | `0 / 78` | Extra gratis (Zustand + rutas): [JSCamp Mód. 05](https://www.jscamp.dev/estado-global-y-react-router/introduccion-a-zustand) | — |
| `B3-C4` | S9–S12 | [Shadcn/ui: Componentes accesibles (`74 lecc.`)](https://cursos.devtalles.com/courses/shadcn-ui) | DevTalles (Gratis) | ⬜ Pendiente | `0 / 74` | Primitivos WAI-ARIA + Tailwind + iconos SVG · Extra gratis: [midulive: SVG → React con SVGR](https://www.youtube.com/watch?v=wVtV8l7FIi0) | — |
| `B3-C5` | S13 | [Testing: Introducción y buenas prácticas](https://codely.com/cursos/testing-introduccion-y-buenas-practicas-o9me) | Codely | ⬜ Pendiente | `0%` | Pirámide de tests, *fakes/stubs/mocks*, *Object Mother* | — |
| `B3-C6` | S13 | [Testing en Frontend](https://codely.com/cursos/testing-en-frontend-odo8) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B3-C7` | S13 | [Arquitectura Hexagonal en Frontend](https://codely.com/cursos/arquitectura-hexagonal-en-frontend-5159) | Codely | ⬜ Pendiente | `0%` | Desacoplar dominio de React para tests ultrarrápidos | — |
| `B3-C8` | S14–S17 | [Next.js App Router (`423 lecc.`)](https://cursos.devtalles.com/courses/nextjs) | DevTalles | ⬜ Pendiente | `0 / 423` | *No usar Legacy PagesRouter* | — |
| `B3-C9` | S14–S17 | [Web Performance (Core Web Vitals)](https://codely.com/cursos/web-performance-u0oh) | Codely | ⬜ Pendiente | `0%` | Optimización de carga y métricas reales | — |
| `B3-C10` | S14–S17 | [Maquetando la web de Codely desde 0](https://codely.com/cursos/maquetando-la-web-de-codely) | Codely | ⏭️ Opcional | `0%` | Iconos SVG en *design system*, Storybook y tests a11y (`Jest Axe`) | — |

### Bloque 4 (Semanas 18–20 · `~60–70 h`) — Modelado de Datos y PostgreSQL de Producción

| ID | Sem. | Curso (enlace directo) | Plataforma | Estado | Avance | Notas / Recursos extra | Fin |
|---|---|---|---|---|---|---|---|
| `B4-C1` | S18–S20 | [SQL de cero con PostgreSQL (`184 lecc.`)](https://cursos.devtalles.com/courses/sql-con-postgres) | DevTalles | ⬜ Pendiente | `0 / 184` | DDL/DML, ER, normalización, `JOIN`s, subconsultas, vistas, transacciones, *triggers*, índices (Docker) | — |
| `B4-C2` | S18–S20 | [Módulo 10: SQL (`22 clases`)](https://www.jscamp.dev/sql/introduccion-a-sql) | JSCamp (Gratis) | ⏭️ Opcional | `0 / 22` | Repaso rápido opcional | — |

### Bloque 5 (Semanas 21–28 · `~160–190 h`) — Node.js, Seguridad, NestJS, Testing E2E, DDD y Microservicios

| ID | Sem. | Curso (enlace directo) | Plataforma | Estado | Avance | Notas / Recursos extra | Fin |
|---|---|---|---|---|---|---|---|
| `B5-C1` | S21–S23 | [Node.js: De cero a experto (`391 lecc.`, vigente)](https://cursos.devtalles.com/courses/nodejs-de-cero-a-experto) | DevTalles | ⬜ Pendiente | `0 / 391` | Clean Arch, REST, Prisma + Postgres/Mongo, WebSockets, webhooks, testing; *no Legacy 287* | — |
| `B5-C2` | S21–S23 | [Node - Auth REST con Clean Architecture (`44 lecc.`)](https://cursos.devtalles.com/courses/node-clean-architecture) | DevTalles | ⬜ Pendiente | `0 / 44` | En TypeScript | — |
| `B5-C3` | S21–S23 | [Auth, Sesiones, Cookies `HttpOnly` y JWT](https://www.youtube.com/watch?v=UqnnhAZxRac) | Midudev (Gratis) | ⬜ Pendiente | `0%` | `bcrypt`, `SameSite`, anti-SQLi, `CORS`, `Zod` · [Repo](https://github.com/midudev/curso-node-js) | — |
| `B5-C4` | S21–S23 | [Módulo 06: Backend Node.js y Express (`32 clases`)](https://www.jscamp.dev/backend-con-nodejs-y-express/que-es-nodejs-y-casos-de-uso) | JSCamp (Gratis) | ⬜ Pendiente | `0 / 32` | Refuerzo práctico de seguridad defensiva | — |
| `B5-C5` | S24–S25 | [NestJS: Backend escalable (`228 lecc.`)](https://cursos.devtalles.com/courses/nest) | DevTalles | ⬜ Pendiente | `0 / 228` | DI, TypeORM/Postgres, DTOs, JWT/RBAC, archivos, OpenAPI/Swagger, deploy | — |
| `B5-C6` | S26 | [NestJS + Testing Unitario y E2E (`123 lecc.`)](https://cursos.devtalles.com/courses/NestJS-Testing) | DevTalles | ⬜ Pendiente | `0 / 123` | — | — |
| `B5-C7` | S26 | [TDD: Test-Driven Development](https://codely.com/cursos/tdd-test-driven-development-uxw9) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B5-C8` | S26 | [Módulo 07: Testing API (`Zod`) y Playwright E2E (`9 clases`)](https://www.jscamp.dev/testing/configuracion-para-crear-tests) | JSCamp (Gratis) | ⬜ Pendiente | `0 / 9` | Clase directa: [Playwright E2E](https://www.jscamp.dev/testing/test-e2e-playwright) | — |
| `B5-C9` | S27–S28 | [Principios SOLID y Clean Code (`70 lecc.`)](https://cursos.devtalles.com/courses/solid-clean-code) | DevTalles | ⬜ Pendiente | `0 / 70` | — | — |
| `B5-C10` | S27–S28 | [Arquitectura Hexagonal](https://codely.com/cursos/arquitectura-hexagonal-t5m4) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B5-C11` | S27–S28 | [DDD en TypeScript: Modelado y Arquitectura](https://codely.com/cursos/ddd-en-typescript-modelado-y-arquitectura-w9e6) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B5-C12` | S27–S28 | [Diseño de Infraestructura: Caché (Redis)](https://codely.com/cursos/diseno-de-infraestructura-cache-c4ch) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B5-C13` | S27–S28 | [Diseño de Infraestructura: Transacciones](https://codely.com/cursos/diseno-de-infraestructura-transacciones-tx4n) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B5-C14` | S27–S28 | [Diseño de Infraestructura: Colas con RabbitMQ](https://codely.com/cursos/diseno-de-infraestructura-rabbitmq-como-cola-de-mensajeria-8r84) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B5-C15` | S27–S28 | [NestJS + Microservicios (`199 lecc.`)](https://cursos.devtalles.com/courses/nestjs-microservicios) | DevTalles | ⬜ Pendiente | `0 / 199` | Mensajería asíncrona, gateways y múltiples bases de datos | — |

### Bloque 6 (Semanas 29–32 · `~80–95 h`) — Docker + VPS HTTPS, CI/CD, Observabilidad, IA con Guardrails y Proyecto Final

| ID | Sem. | Curso (enlace directo) | Plataforma | Estado | Avance | Notas / Recursos extra | Fin |
|---|---|---|---|---|---|---|---|
| `B6-C1` | S29 | [Docker desde CERO + VPS Hardening + Caddy (`2h 55m`)](https://www.youtube.com/watch?v=aYwcDTJdczQ) | Soy Dalto / Est. 219 (Gratis) | ⬜ Pendiente | `00:00:00 / 02:54:39` | Node 24 + Postgres 17, `read_only`/`cap_drop`, Caddy 2 · [Código](https://estudio219.com/?curso=docker) | — |
| `B6-C2` | S29 | [Docker - Guía práctica (`134 lecc.`)](https://cursos.devtalles.com/courses/docker-guia-practica) | DevTalles | ⬜ Pendiente | `0 / 134` | Multi-stage, redes, multi-arch · Opcional: [JSCamp Mód. 13](https://www.jscamp.dev/devops-y-docker/que-es-docker) | — |
| `B6-C3` | S30 | [Integración Continua con GitHub Actions](https://codely.com/cursos/integracion-continua-con-github-actions-xmhl) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B6-C4` | S30 | [Dependabot y seguridad de dependencias](https://codely.com/cursos/dependabot-tu-repo-al-dia-de-forma-segura-y-automatica-d3p3) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B6-C5` | S30 | [Módulo 12: CI/CD con GitHub Actions (`18 clases`)](https://www.jscamp.dev/cicd/que-es-github-actions) | JSCamp (Gratis) | ⬜ Pendiente | `0 / 18` | — | — |
| `B6-C6` | S30 | [Gestión de Logs con Loki y Grafana](https://codely.com/cursos/gestion-de-logs-con-loki-y-grafana-15r2) | Codely | ⬜ Pendiente | `0%` | Observabilidad: logs centralizados | — |
| `B6-C7` | S30 | [Monitoring con Prometheus](https://codely.com/cursos/monitoring-con-prometheus-q7zn) | Codely | ⬜ Pendiente | `0%` | Observabilidad: métricas | — |
| `B6-C8` | S30 | [Arquitectura Limpia en la era de la IA (`97 lecc.`)](https://cursos.devtalles.com/courses/arquitectura-limpia-ai) | DevTalles | ⬜ Pendiente | `0 / 97` | — | — |
| `B6-C9` | S30 | [Agent Harness: De revisar código a revisar outputs](https://codely.com/cursos/agent-harness-de-revisar-codigo-a-revisar-outputs-4g4r) | Codely | ⬜ Pendiente | `0%` | Barreras deterministas para IA | — |
| `B6-C10` | S30 | [Spec-Driven Development con OpenSpec](https://codely.com/cursos/spec-driven-development-con-openspec-0p3n) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B6-C11` | S30 | [Codex (`151 lecc.`)](https://cursos.devtalles.com/courses/codex) *(o [Claude Code, `197 lecc.`](https://cursos.devtalles.com/courses/claude-code-guia-completa))* | DevTalles | ⬜ Pendiente | `0%` | Elegir 1 (agentes, skills, MCP y Spec-Driven Dev) | — |
| `B6-C12` | S30 | [Módulo 09: IA para Developers (`24 clases`)](https://www.jscamp.dev/inteligencia-artificial/que-es-la-ia) | JSCamp (Gratis) | ⬜ Pendiente | `0 / 24` | LLMs, streaming y *rate-limiting* en backend | — |

### Proyectos Hito de Portafolio (Repositorios Independientes · detalle en [`./PROJECT.md`](./PROJECT.md))

| Hito | Semana objetivo | Estado | Repositorio local | URL GitHub / Demo | Revisión Senior |
|---|---|---|---|---|---|
| **Hito 1** — App Web TS Puro + Vite + Tailwind | Semana 8 | ⬜ Pendiente | `..\hito-1-ts-web-app` *(por crear)* | — | Pendiente |
| **Hito 2** — App Frontend/SSR Next.js + Hexagonal + Tests | Semana 17 | ⬜ Pendiente | `..\hito-2-nextjs-frontend-pro` *(por crear)* | — | Pendiente |
| **Hito 3** — SaaS Full Stack Producción (NestJS + Docker + CI/CD) | Semanas 31–32 | ⬜ Pendiente | `..\hito-3-saas-fullstack-produccion` *(por crear)* | — | Pendiente |

---

## 4. Radar de Puntos Débiles y Deuda Técnica (Compartido IA ↔ Asesor Senior)

> Cada vez que una revisión de IA o del asesor senior detecte un error recurrente o una laguna conceptual, se registra aquí hasta demostrar dominio en dos prácticas consecutivas.

| Fecha | Área | Hallazgo / Laguna detectada | Origen | Estado |
|---|---|---|---|---|
| `2026-12-21` | Accesibilidad / ARIA | Vigilar el anti-patrón `role="slider"` en carruseles mostrado en Soy Dalto (`08:11:05`); usar roles ARIA válidos y HTML semántico nativo. | Auditoría previa | 🟡 Vigilar en Bloque 1 |
| `2026-12-21` | HTML / Gráficos | `<svg>` inline accesible (`aria-hidden="true"`, `focusable="false"`, `role="img"`, `<title>`) — cubierto en `B1-C1b`; validar en PRs de `T-B1-01` y `T-B1-02`. | Auditoría previa | 🟡 Validar en `T-B1-01` / `T-B1-02` |

---

## 5. Bitácora Breve de Avance

- **`2026-12-21`:** Fusión de `RUTA_MAESTRA_FULLSTACK.md` en `STATE.md` como documento único de guía y control (`1 curso = 1 fila` con todos los enlaces, semanas y notas preservados) y creación de `README.md` raíz. Respaldo histórico original intacto en `artefactos/05_ruta_maestra_fullstack_final.md`.
- **`2026-12-21`:** Inicialización del repositorio `ruta-maestra-fullstack`, separación de auditoría de KeepCoding, arquitectura de memoria con `STATE.md`, `TASK.md` y `./practicas/`, y asignación de primera práctica `T-B1-01`. Línea base: Mes 1 de Lexpin cerrado (Internet/HTTP + Bash) y hora `06:00:00` en HTML/CSS de Soy Dalto.
