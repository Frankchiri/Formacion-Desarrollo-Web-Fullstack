# Ruta Maestra Full Stack "Sin Concesiones" (100% Video en Español)

> [!IMPORTANT]
> **Resumen operativo de tu plan personalizado:**
> - **Modalidad:** **100% formación en video y en español** (cero cursos basados en lectura).
> - **Disponibilidad y duración:** **`4 horas diarias` de lunes a viernes (`20 h/semana`) + refuerzo opcional en fin de semana (`2–4 h`)** = **32 semanas (~7,5 meses)** de inmersión técnica real sin tiempos muertos.
> - **Punto de partida exacto:** Mes 1 de Lexpin completado (conceptos de Internet/HTTP + consola Bash ya cubiertos; suscripción mensual cancelada antes del Mes 2) y avance actual en la **hora `06:00:00` de `24:01:02`** del curso de HTML y CSS de Soy Dalto.
> - **Criterio de diseño:** Máxima calidad y completitud técnica por encima del costo, combinando lo mejor de **DevTalles PRO**, **Codely Pro**, **JSCamp (Midudev)** y **2 cursos seleccionados de Soy Dalto** (*HTML/CSS 2024* y *Docker nov. 2026*).
> - *(Nota: La auditoría forense del PDF oficial de KeepCoding de julio 2026 se encuentra separada en [auditoria_keepcoding_fullstack.md](file:///C:/Users/Madelein/.gemini/antigravity/brain/8aeaec35-b9e7-4116-844f-43e6888b41d4/auditoria_keepcoding_fullstack.md) y guardada en tu repositorio en [04_auditoria_keepcoding_fullstack.md](file:///C:/Users/Madelein/Proyectos/ruta-maestra-fullstack/artefactos/04_auditoria_keepcoding_fullstack.md)).*

---

## 1. Arquitectura de Plataformas y Enlaces Directos de Acceso

Cada tecnología está asignada exclusivamente a la plataforma en video en español que mejor la enseña hoy. Activa cada una solo en la semana indicada:

| Plataforma / Instructor | Rol dentro de tu formación | URL oficial de la plataforma | Cuándo activarla / Costo |
|---|---|---|---|
| **Soy Dalto (`@soydalto`)** | **Solo 2 cursos gratuitos seleccionados:** *HTML y CSS (2024)* y *Docker desde CERO (nov. 2026 con Estudio 219)*. *(No usar sus cursos de JS de 2020–2021).* | https://www.youtube.com/@soydalto | **Semana 1** (**Gratis · \$0 USD**) |
| **JSCamp — Midudev** | Bootcamp práctico gratuito en video (`305+ clases`) para reforzar DOM/XSS, validación con `Zod`, seguridad en Node, **Playwright E2E** y GitHub Actions. | https://www.jscamp.dev *(Repo: https://github.com/midudev/jscamp)* | **Semana 1** (**Gratis · \$0 USD**) |
| **DevTalles PRO — Fernando Herrera** | **Columna vertebral práctica de construcción:** Git, JS Moderno, TS Moderno, Tailwind, React en TS, TanStack Query, Zustand, Shadcn/ui, Next.js, PostgreSQL, Node.js, NestJS, Microservicios, Testing y Clean Architecture. | Plataforma: https://cursos.devtalles.com <br>Suscripción PRO: https://cursos.devtalles.com/pages/devtalles-pro | **Semana 2** (**\$198 USD/año** o **\$18 USD/mes**; *ignorar siempre cursos con prefijo `Legacy -`*) |
| **Codely Pro Standard** | **Capa de ingeniería nivel Mid/Senior:** Arquitectura CSS/Tailwind, TypeScript Avanzado, Testing Frontend, TDD, Arquitectura Hexagonal, DDD en TypeScript, Caché/Transacciones, GitHub Actions, Observabilidad y Agent Harnesses. | Plataforma: https://codely.com <br>Catálogo: https://codely.com/cursos <br>Suscripción: https://codely.com/precios | **Semana 2** *(o desde Semana 7)* (**299 €/año** Standard o **19 €/mes** Lite mensual) |

> [!TIP]
> **Cómo sumar revisión de código humana 1 a 1 en vivo:** Al cerrar cada uno de los **3 Proyectos Hito (Semanas 8, 17 y 32)**, agenda **1 o 2 sesiones en vivo** con un Senior/Tech Lead Full Stack hispanohablante (por ejemplo en https://mentorcruise.com filtrando idioma *Spanish*, en las sesiones en vivo de `+DevTalles` https://cursos.devtalles.com/courses/mas-DevTalles o en el itinerario con mentoría de https://www.jscamp.dev) exclusivamente para auditar tus Pull Requests en GitHub y hacer simulacros de entrevista técnica.

---

## 2. Cronograma Maestro Intensivo de 32 Semanas (`4 horas/día` Lun–Vie = `20 h/sem` + extra opcional fin de semana)

> **Regla diaria de ejecución (`4 horas/día`):**
> - **Horas 1 y 2 (`120 min` — Estudio activo):** Ver el video en español con VS Code abierto, pausando, escribiendo cada línea a mano y entendiendo el *porqué* sin copiar/pegar.
> - **Horas 3 y 4 (`120 min` — Práctica deliberada):** Con el video cerrado, resolver ejercicios, depurar errores y construir tu proyecto propio aplicando lo visto ese día.

```mermaid
flowchart LR
    B1["Semanas 1-3: HTML/CSS, Tailwind y Git"] --> B2["Semanas 4-8: JS Moderno y TypeScript Avanzado"]
    B2 --> B3["Semanas 9-17: React TS, Estado, Testing UI, Hexagonal Front y Next.js"]
    B3 --> B4["Semanas 18-20: Modelado SQL y PostgreSQL"]
    B4 --> B5["Semanas 21-28: Node, Seguridad, NestJS, Microservicios, DDD y Testing E2E"]
    B5 --> B6["Semanas 29-32: Docker VPS HTTPS, CI/CD, Observabilidad, IA Guardrails y Proyecto Final"]
```

---

### Bloque 1 (Semanas 1 a 3 · `~60–70 h`) — Maquetación Avanzada, Arquitectura CSS/Tailwind y Git Profesional

- [ ] **Semana 1 y primera mitad de Semana 2 — Terminar HTML5/CSS3 Moderno y Productividad en VS Code:**
  1. **Soy Dalto (YouTube · Gratis)** — *Curso de HTML y CSS desde CERO (Completo)* (retomar exactamente en la **hora `06:00:00` hasta `24:01:02`**; saltar el segmento comercial de hosting compartido `19:31:07–20:09:16` y no usar `role="slider"` en carruseles):
     - Enlace directo a la hora 6: https://www.youtube.com/watch?v=ELSm-G201Ls&t=21600s
     - Plataforma canal: https://www.youtube.com/@soydalto
  2. **DevTalles (Gratis)** — *Visual Studio Code: Mejora tu velocidad para codificar* (`51 lecciones`):
     - Curso: https://cursos.devtalles.com/courses/visual-studio-code
     - *(Alternativa gratuita en YouTube de Soy Dalto, `2h 20m`: https://www.youtube.com/watch?v=TbzrOz8HbFM)*

- [ ] **Segunda mitad de Semana 2 — Tailwind CSS, Accesibilidad Visual y Arquitectura de Estilos:**
  1. **DevTalles** — *TailwindCSS: Para desarrolladores de software* (`51 lecciones`):
     - Curso: https://cursos.devtalles.com/courses/tailwindcss-para-desarrolladores
  2. **Codely** — *Tailwind CSS: Arquitectura y buenas prácticas*:
     - Curso: https://codely.com/cursos/tailwind-css-arquitectura-y-buenas-practicas-7a1l
  3. **Codely** — *Buenas prácticas con CSS: Colores (`oklch` y contraste accesible)* + *Light & Dark Themes Accesibles*:
     - Colores: https://codely.com/cursos/buenas-practicas-con-css-colores-wuzn
     - Temas accesibles: https://codely.com/cursos/light-dark-themes-accesibles-0yci

- [ ] **Semana 3 — Git y GitHub Completo para Trabajo en Equipo:**
  1. **DevTalles** — *GIT+GitHub: Control de versiones desde Cero* (**edición vigente de `132 lecciones`**: ramas, conflictos, `stash`, `rebase`, `cherry-pick`, `revert`, tags, SSH y Pull Requests; *no usar la edición Legacy de 119 lecciones*):
     - Curso: https://cursos.devtalles.com/courses/git-github-control-versiones-desde-cero

---

### Bloque 2 (Semanas 4 a 8 · `~100–115 h`) — Dominio Profundo de JavaScript Moderno y TypeScript Avanzado

- [ ] **Semanas 4, 5 y 6 — JavaScript Moderno (`'use strict'`, ES Modules, Vite, Event Loop, Asincronía, DOM y Calidad con ESLint):**
  1. **DevTalles** — *JavaScript Moderno: Guía para dominar el lenguaje* (`229 lecciones`):
     - Curso: https://cursos.devtalles.com/courses/javascript-moderno
  2. **JSCamp / Midudev (Gratis)** — *Módulo 03: JavaScript* (`28 clases` + exámenes interactivos: delegación de eventos, `Optional Chaining`, `fetch`, prevención de inyecciones XSS en DOM, módulos y Web Components):
     - Inicio del módulo: https://www.jscamp.dev/javascript/introduccion-a-javascript
     - Índice general del bootcamp: https://www.jscamp.dev/#bootcamp-content
  3. **Codely** — *Garantiza la calidad de código en JavaScript y TypeScript con ESLint*:
     - Curso: https://codely.com/cursos/garantiza-la-calidad-de-codigo-en-javascript-y-typescript-con-eslint-7ym8

- [ ] **Semanas 7 y 8 — TypeScript Estricto y Avanzado (DX, Genéricos, Narrowing, `satisfies` y Utility Types):**
  1. **DevTalles** — *TypeScript: Tu completa guía y manual de mano* (**edición moderna nueva de `45 lecciones` + 50 scripts**; *no usar la Legacy de 115 lecciones*):
     - Curso: https://cursos.devtalles.com/courses/typescript-moderno
  2. **JSCamp / Midudev (Gratis)** — *Módulo 08: TypeScript* (`18 clases` + exámenes):
     - Inicio del módulo: https://www.jscamp.dev/typescript/que-es-typescript
  3. **Codely** — Trilogía de dominio profesional de TypeScript:
     - *De JavaScript a TypeScript*: https://codely.com/cursos/de-javascript-a-typescript-nowm
     - *TypeScript Avanzado: Más allá de `any`*: https://codely.com/cursos/typescript-avanzado-mas-alla-de-any-reg5
     - *TypeScript Avanzado: Mejora tu Developer eXperience*: https://codely.com/cursos/typescript-avanzado-mejora-tu-developer-experience-p7en

- [ ] **Entregable Hito 1 (Fin de Semana 8):**
  - Construir y desplegar desde cero una aplicación web propia en **TypeScript estricto + Vite + Tailwind CSS + ESLint**, consumiendo una API REST pública con manejo de estados de carga/error, cancelación con `AbortController` y persistencia local.

---

### Bloque 3 (Semanas 9 a 17 · `~180–200 h`) — Ingeniería Frontend: React con TypeScript, Estado, Testing UI, Arquitectura Hexagonal y Next.js

- [ ] **Semanas 9, 10, 11 y 12 — React Moderno 100% con TypeScript y Ecosistema Estándar de la Industria:**
  1. **DevTalles** — *React: de cero a experto* (**edición vigente de `452 lecciones` basada 100% en TypeScript**; *evitar las ediciones Legacy de 520 o v16/17*):
     - Curso: https://cursos.devtalles.com/courses/react-de-cero
  2. **DevTalles (Gratis)** — *TanStack Query - Un poderoso gestor de estado asíncrono* (`83 lecciones`):
     - Curso: https://cursos.devtalles.com/courses/tanstack-query
  3. **DevTalles** — *Zustand: Gestor de estado para React* (`78 lecciones`):
     - Curso: https://cursos.devtalles.com/courses/zustand-gestor-de-estado-para-react
     - *(Práctica adicional gratuita de Zustand y rutas protegidas en JSCamp Módulo 05: https://www.jscamp.dev/estado-global-y-react-router/introduccion-a-zustand)*
  4. **DevTalles (Gratis)** — *Shadcn/ui: Componentes accesibles y personalizables* (`74 lecciones`, primitivos accesibles WAI-ARIA + Tailwind + iconos SVG):
     - Curso: https://cursos.devtalles.com/courses/shadcn-ui

- [ ] **Semana 13 — Testing de Componentes Frontend y Arquitectura Hexagonal en UI:**
  1. **Codely** — *Testing: Introducción y buenas prácticas* (pirámide de tests, *fakes/stubs/mocks*, *Object Mother*):
     - Curso: https://codely.com/cursos/testing-introduccion-y-buenas-practicas-o9me
  2. **Codely** — *Testing en Frontend*:
     - Curso: https://codely.com/cursos/testing-en-frontend-odo8
  3. **Codely** — *Arquitectura Hexagonal en Frontend* (desacoplar dominio de componentes React para tests ultrarrápidos):
     - Curso: https://codely.com/cursos/arquitectura-hexagonal-en-frontend-5159

- [ ] **Semanas 14, 15, 16 y 17 — Next.js para Producción y Rendimiento Web (Core Web Vitals):**
  1. **DevTalles** — *Next.js: El framework de React para producción* (**edición vigente App Router de `423 lecciones`**; *no usar la Legacy PagesRouter*):
     - Curso: https://cursos.devtalles.com/courses/nextjs
  2. **Codely** — *Web Performance* (optimización de carga, métricas y rendimiento real):
     - Curso: https://codely.com/cursos/web-performance-u0oh

- [ ] **Entregable Hito 2 (Fin de Semana 17):**
  - Aplicación propia en **Next.js (App Router) + TypeScript + Tailwind + Shadcn/ui + TanStack Query + Zustand**, con dominio desacoplado y suite de pruebas unitarias y de componentes.

---

### Bloque 4 (Semanas 18 a 20 · `~60–70 h`) — Modelado de Datos y PostgreSQL de Producción

- [ ] **Semanas 18, 19 y 20 — Diseño Relacional, Normalización y SQL Avanzado en PostgreSQL Real:**
  1. **DevTalles** — *SQL de cero: Tu guía práctica con PostgreSQL* (`184 lecciones` levantando PostgreSQL en contenedor: DDL/DML, modelo Entidad-Relación, normalización, `JOIN`s, subconsultas, constraints, vistas, transacciones, funciones, *triggers* e índices):
     - Curso: https://cursos.devtalles.com/courses/sql-con-postgres
  2. **JSCamp / Midudev (Gratis · Repaso rápido opcional)** — *Módulo 10: SQL* (`22 clases`):
     - Inicio del módulo: https://www.jscamp.dev/sql/introduccion-a-sql

---

### Bloque 5 (Semanas 21 a 28 · `~160–190 h`) — Backend Empresarial, Seguridad Defensiva, NestJS, Colas/Microservicios, DDD y Testing E2E

- [ ] **Semanas 21, 22 y 23 — Node.js a Fondo, Clean Architecture, ORMs y Seguridad Web Defensiva:**
  1. **DevTalles** — *Node.Js: De cero a experto* (**edición vigente de `391 lecciones`**: arquitectura limpia, APIs REST, ORM **Prisma** + PostgreSQL y MongoDB, WebSockets, carga de archivos, webhooks y testing; *no usar la Legacy de 287 lecciones*):
     - Curso: https://cursos.devtalles.com/courses/nodejs-de-cero-a-experto
  2. **DevTalles** — *Node - Autenticación Rest con Clean Architecture* (`44 lecciones` en TypeScript):
     - Curso: https://cursos.devtalles.com/courses/node-clean-architecture
  3. **Midudev (YouTube + JSCamp · Gratis)** — Seguridad defensiva práctica en backend (`bcrypt`, sesiones, **Cookies `HttpOnly` + `SameSite`**, `JWT`, prevención de SQL Injection, `CORS` y validación de esquemas con `Zod`):
     - Clase magistral de Autenticación, Sesiones, Cookies y JWT: https://www.youtube.com/watch?v=UqnnhAZxRac *(Repo: https://github.com/midudev/curso-node-js)*
     - JSCamp Módulo 06 (*Backend con Node.js y Express*, `32 clases`): https://www.jscamp.dev/backend-con-nodejs-y-express/que-es-nodejs-y-casos-de-uso

- [ ] **Semanas 24 y 25 — Framework Backend Empresarial: NestJS + PostgreSQL + Auth RBAC + OpenAPI/Swagger:**
  1. **DevTalles** — *Nest: Desarrollo backend escalable con Node* (`228 lecciones`: inyección de dependencias, TypeORM/PostgreSQL, DTOs, autenticación JWT + autorización por roles, subida de archivos, documentación **OpenAPI/Swagger** y despliegue):
     - Curso: https://cursos.devtalles.com/courses/nest

- [ ] **Semana 26 — Testing Backend (Unitario/Integración), TDD y Testing End-to-End con Playwright:**
  1. **DevTalles** — *NestJS + Testing: Pruebas unitarias y end to end (e2e)* (`123 lecciones`):
     - Curso: https://cursos.devtalles.com/courses/NestJS-Testing
  2. **Codely** — *TDD: Test-Driven Development*:
     - Curso: https://codely.com/cursos/tdd-test-driven-development-uxw9
  3. **JSCamp / Midudev (Gratis)** — *Módulo 07: Testing de API con `Zod` y Testing E2E con `Playwright`* (`9 clases`):
     - Inicio del módulo: https://www.jscamp.dev/testing/configuracion-para-crear-tests
     - Clase directa de Playwright E2E: https://www.jscamp.dev/testing/test-e2e-playwright

- [ ] **Semanas 27 y 28 — SOLID, Arquitectura Hexagonal, DDD en TypeScript, Caché (Redis), Transacciones y Colas/Microservicios:**
  1. **DevTalles** — *Principios SOLID y Clean Code* (`70 lecciones`):
     - Curso: https://cursos.devtalles.com/courses/solid-clean-code
  2. **Codely** — *Arquitectura Hexagonal* + *DDD en TypeScript: Modelado y Arquitectura*:
     - Arquitectura Hexagonal: https://codely.com/cursos/arquitectura-hexagonal-t5m4
     - DDD en TypeScript: https://codely.com/cursos/ddd-en-typescript-modelado-y-arquitectura-w9e6
  3. **Codely** — *Diseño de Infraestructura: Caché (Redis), Transacciones y Colas de Mensajería (RabbitMQ)*:
     - Caché: https://codely.com/cursos/diseno-de-infraestructura-cache-c4ch
     - Transacciones: https://codely.com/cursos/diseno-de-infraestructura-transacciones-tx4n
     - Colas con RabbitMQ: https://codely.com/cursos/diseno-de-infraestructura-rabbitmq-como-cola-de-mensajeria-8r84
  4. **DevTalles** — *NestJS + Microservicios: Aplicaciones escalables y modulares* (`199 lecciones`, mensajería asíncrona, gateways y múltiples bases de datos):
     - Curso: https://cursos.devtalles.com/courses/nestjs-microservicios

---

### Bloque 6 (Semanas 29 a 32 · `~80–95 h`) — Docker + VPS Cloud HTTPS, CI/CD, Observabilidad, Ingeniería con Agentes IA y Proyecto Final

- [ ] **Semana 29 — Contenedores Docker, Hardening en VPS Linux y Proxy HTTPS Automático:**
  1. **Soy Dalto / Estudio 219 (YouTube · Gratis)** — *Curso de DOCKER desde CERO (Completo)* (`2h 55m`, nov. 2026: Node 24 + PostgreSQL 17, usuario sin privilegios, `healthcheck`s, tests en contenedor, despliegue en VPS Linux con hardening `read_only`/`cap_drop` y HTTPS automático con **Caddy 2**):
     - Curso en YouTube: https://www.youtube.com/watch?v=aYwcDTJdczQ
     - Código descargable oficial: https://estudio219.com/?curso=docker
  2. **DevTalles** — *Docker - Guía práctica de uso para desarrolladores* (`134 lecciones`, imágenes multi-etapa, redes y builds multi-arquitectura):
     - Curso: https://cursos.devtalles.com/courses/docker-guia-practica
     - *(Refuerzo opcional gratuito en JSCamp Módulo 13: https://www.jscamp.dev/devops-y-docker/que-es-docker)*

- [ ] **Semana 30 — CI/CD con GitHub Actions, Observabilidad (Logs/Métricas) e Ingeniería con Agentes de IA y Guardrails:**
  1. **Codely + JSCamp** — *Integración Continua y Automatización con GitHub Actions*:
     - Codely (*CI con GitHub Actions*): https://codely.com/cursos/integracion-continua-con-github-actions-xmhl
     - Codely (*Dependabot y seguridad de dependencias*): https://codely.com/cursos/dependabot-tu-repo-al-dia-de-forma-segura-y-automatica-d3p3
     - JSCamp Módulo 12 (*CI/CD con GitHub Actions*, `18 clases`, Gratis): https://www.jscamp.dev/cicd/que-es-github-actions
  2. **Codely** — *Observabilidad en Producción (Logs centralizados y Métricas)*:
     - *Gestión de Logs con Loki y Grafana*: https://codely.com/cursos/gestion-de-logs-con-loki-y-grafana-15r2
     - *Monitoring con Prometheus*: https://codely.com/cursos/monitoring-con-prometheus-q7zn
  3. **DevTalles + Codely + JSCamp** — *Spec-Driven Development, Agent Harnesses y Barreras Deterministas para IA*:
     - DevTalles (*Arquitectura Limpia: Desarrollo de Software en la era del IA*, `97 lecciones`): https://cursos.devtalles.com/courses/arquitectura-limpia-ai
     - Codely (*Agent Harness: De revisar código a revisar outputs*): https://codely.com/cursos/agent-harness-de-revisar-codigo-a-revisar-outputs-4g4r
     - Codely (*Spec-Driven Development con OpenSpec*): https://codely.com/cursos/spec-driven-development-con-openspec-0p3n
     - DevTalles (*Codex: agentes, skills, MCP y Spec-Driven Development*, `151 lecciones` — o *Claude Code*, `197 lecciones`): https://cursos.devtalles.com/courses/codex | https://cursos.devtalles.com/courses/claude-code-guia-completa
     - JSCamp Módulo 09 (*Inteligencia Artificial para Developers: LLMs, streaming y rate-limiting en backend*, `24 clases`, Gratis): https://www.jscamp.dev/inteligencia-artificial/que-es-la-ia

- [ ] **Semanas 31 y 32 — Entregable Hito 3 (Proyecto Estrella Full Stack de Graduación):**
  - Construir 100% desde cero (con dominio de negocio propio, sin clonar proyectos de clase) una plataforma SaaS Full Stack en producción:
    - **Frontend:** Next.js (App Router) + TypeScript estricto + Tailwind CSS + Shadcn/ui + TanStack Query + Zustand.
    - **Backend:** NestJS (Arquitectura Hexagonal/Limpia) + PostgreSQL + Prisma/TypeORM + Redis (caché/*rate-limit*) + cola asíncrona + documentación OpenAPI/Swagger + autenticación segura con Cookies `HttpOnly` y roles (RBAC).
    - **Calidad y Operaciones:** Suite de tests unitarios, integración y **Playwright E2E** ejecutándose automáticamente en cada Pull Request mediante **GitHub Actions**, desplegada con **Docker Compose** en un VPS Linux con dominio propio, HTTPS vía **Caddy** y logs/monitoreo activos.

---

## 3. Reglas Innegociables de Estudio para Garantizar Nivel Empleable

1. **Proporción estricta `40% video / 60% código`:** Jamás avances tres videos seguidos sin tocar el teclado. Cada bloque diario de 4 horas exige al menos 2 horas de escritura, depuración y experimentación propia.
2. **Prohibición de clones en tu portafolio:** Los proyectos guiados de los cursos (*DevJobs*, *TesloShop*, etc.) sirven de entrenamiento, pero tus **3 Proyectos Hito** deben resolver problemas de un dominio distinto diseñado por ti, alojados en repositorios limpios dentro de `C:\Users\Madelein\Proyectos\`.
3. **Filtro anti-Legacy:** En DevTalles verifica siempre que la URL del curso coincida exactamente con los enlaces de este documento y que el título **no** empiece por `Legacy -`.
4. **Uso responsable de IA:** Durante las Semanas 1 a 28 escribe tú misma toda la lógica base (puedes usar IA como tutor socrático para explicar un error o revisar un PR tuyo, nunca para autocompletar ejercicios que aún estás aprendiendo). En la Semana 30 pasarás formalmente a orquestar agentes con especificaciones, tipos estrictos y barreras de tests.
