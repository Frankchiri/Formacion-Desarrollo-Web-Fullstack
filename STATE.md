# STATE.md — Ruta Maestra Full Stack y Control de Avance

> **Única Fuente de Verdad (*Single Source of Truth*):** Tu guía completa de 34 semanas con enlaces directos a cada plataforma/curso y el control vivo de tu progreso (minuto/lección exacta, suscripciones, hitos y radar de puntos débiles).
> - **Rutina diaria (`4 h/día` Lun–Vie = `20 h/sem` + extra opcional fin de semana):** **`2 h` estudio activo** (video en español + VS Code abierto escribiendo a mano) + **`2 h` práctica deliberada** (video cerrado).
> - **Reglas pedagógicas y técnicas:** [`./RULES.md`](./RULES.md) · **Práctica activa y rúbricas:** [`./TASK.md`](./TASK.md) · **Detalle de los 3 Hitos:** [`./PROJECT.md`](./PROJECT.md).

---

## 1. Posición Actual (Snapshot)

- **Última actualización:** `2026-12-27`
- **Bloque activo:** **Bloque 1 (Semanas 1–3)** — *Maquetación Avanzada, Arquitectura CSS/Tailwind y Git Profesional*
- **Semana en curso:** `Semana 1 / 34`
- **Curso en curso:** `B1-C1` — **Soy Dalto** · *Curso de HTML y CSS desde CERO (Completo)* (`ELSm-G201Ls`)
- **Punto exacto del curso:** **`06:00:00 / 24:01:02`** (`25%`) — [Retomar en YouTube (hora 6)](https://www.youtube.com/watch?v=ELSm-G201Ls&t=21600s)
- **Práctica activa asignada:** `T-B1-01` (*Landing de Conferencia Técnica en HTML5 Semántico, Formularios Nativos, BEM y Flexbox*) → ver [`./TASK.md`](./TASK.md)
- **Próximo hito de portafolio:** **Hito 1** (Fin de Semana 10 — App Web en TypeScript Puro + Vite + Tailwind)

---

## 2. Plataformas, Enlaces Oficiales y Suscripciones

Activa cada suscripción únicamente en la semana indicada.

| Plataforma / Servicio | Enlaces oficiales | Rol en tu formación | Estado actual / Costo | Notas / Acción pendiente |
|---|---|---|---|---|
| **Lexpin Online** *(Bootcamp mensual)* | — | Base inicial (Internet/HTTP + Bash) | 🟡 **Baja pendiente** *(Mes 1 pagado)* | Cancelar renovación antes del Mes 2. |
| **Soy Dalto (`@soydalto`)** | [Canal YouTube](https://www.youtube.com/@soydalto) | Solo 2 cursos seleccionados: *HTML/CSS (2024)* y *Docker (nov. 2026)* | ✅ **Activo** · Semana 1 (**Gratis · \$0**) | Prohibida su trilogía JS 2020–2021. |
| **JSCamp — Midudev** | [Plataforma](https://www.jscamp.dev) · [Índice](https://www.jscamp.dev/#bootcamp-content) · [Repo](https://github.com/midudev/jscamp) | Refuerzo práctico (`305+ clases`): DOM/XSS, `Zod`, seguridad Node, Playwright E2E, CI/CD | ✅ **Activo** · Semana 1 (**Gratis · \$0**) | Disponible desde Bloque 2. |
| **DevTalles PRO** *(Fernando Herrera)* | [Plataforma](https://cursos.devtalles.com) · [PRO](https://cursos.devtalles.com/pages/devtalles-pro) | Columna vertebral práctica (Lógica `Progra-101`, Git, JS, TS, Tailwind, React, Next, SQL, Node, Nest, Testing, Clean Arch) | ⬜ **Activar Semana 2** (**\$198/año** o **\$18/mes**) | Ignorar siempre cursos con prefijo `Legacy -`. |
| **Codely Pro Standard** | [Plataforma](https://codely.com) · [Catálogo](https://codely.com/cursos) · [Precios](https://codely.com/precios) | Capa Mid/Senior (CSS Arch, TS Avanzado, Testing UI, TDD, Hexagonal, DDD, Redis/RabbitMQ, CI/CD, Observabilidad, IA) | ⬜ **Activar Semana 2** *(o Sem. 9)* (**299 €/año** o **19 €/mes** Lite) | — |
| **Commit Academy** *(BettaTech — Guillem Izquierdo)* | [Plataforma](https://www.commitacademy.io) · [Cursos](https://www.commitacademy.io/cursos) · [Planes](https://www.commitacademy.io/planes) | Fundamentos CS en video 1080p + ejercicios evaluados: Lógica Booleana/Diagramas, Estructuras de Datos y Complejidad `Big O` | ⬜ **Activar Semana 4** (**12,99 €/mes** o **~7,79 €/mes** promo; o compra suelta `13,99–14,99 €`) | Suscribir **1 mes en S4** (cubre `B2-C0a` y, si adelantas `B2-C9`/`B2-C10` en S7–S8 antes del día 30, te cuesta un único mes; o 2 meses puntuales S4 y S9 sin renovación). |
| **MoureDev (`hello-javascript`)** | [Video JS desde Cero](https://www.youtube.com/watch?v=1glVfFxj8a4) · [Repo Katas ES6+](https://github.com/mouredev/hello-javascript/tree/main/Basic) | Gimnasio de `~120 ejercicios` graduados de lógica con funciones puras (`return`) en Node 20+ ES6+ | ⬜ **Disponible Semana 5** (**Gratis · \$0**) | Usar solo `hello-javascript` (Node/JS); descartado su curso de Lógica en Python. |
| **Asesor Senior 1:1 (Code Review)** | [MentorCruise](https://mentorcruise.com) *(ES)* · [`+DevTalles`](https://cursos.devtalles.com/courses/mas-DevTalles) · [JSCamp](https://www.jscamp.dev) | Auditoría de PRs en GitHub y simulacros de entrevista técnica | ⬜ **Por agendar** | Agendar 1–2 sesiones al cierre de Hitos 1, 2 y 3 (Semanas 10, 19 y 34) y prácticas clave. |

---

## 3. Mapa y Tablero Maestro de Cursos (34 Semanas)

```mermaid
flowchart LR
    B1["Semanas 1-3: HTML/CSS, Tailwind y Git"] --> B2["Semanas 4-10: Logica, Algoritmia, JS Moderno y TS Avanzado"]
    B2 --> B3["Semanas 11-19: React TS, Estado, Testing UI, Hexagonal Front y Next.js"]
    B3 --> B4["Semanas 20-22: Modelado SQL y PostgreSQL"]
    B4 --> B5["Semanas 23-30: Node, Seguridad, NestJS, Microservicios, DDD y Testing E2E"]
    B5 --> B6["Semanas 31-34: Docker VPS HTTPS, CI/CD, Observabilidad, IA Guardrails y Proyecto Final"]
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

### Bloque 2 (Semanas 4–10 · `~140–160 h`) — Lógica de Programación, Algoritmia, JavaScript Moderno y TypeScript Avanzado

| ID | Sem. | Curso (enlace directo) | Plataforma | Estado | Avance | Notas / Recursos extra | Fin |
|---|---|---|---|---|---|---|---|
| `B2-C0a` | S4 | [Introducción al Desarrollo de Software y a la Lógica (`14 lecc.` + `13 ejerc.`, `2h 24m`)](https://www.commitacademy.io/cursos/logica-de-programacion) | Commit Academy (BettaTech) | ⬜ Pendiente | `0 / 14` | Pseudocódigo/diagramas, Álgebra de Boole, `scope`, valor vs. referencia, palíndromos, paréntesis · Opcional gratis previo: [Maxi Programa: Programar es resolver problemas (`1h 51m`, 2026)](https://www.youtube.com/watch?v=oJOGVRpEWWA) | — |
| `B2-C0b` | S4–S5 | [Programación para principiantes - Primeros pasos (`Secc. 1–6`: `83/99 lecc.`, `~6,5 h`)](https://cursos.devtalles.com/courses/programacion-para-principiantes) | DevTalles | ⬜ Pendiente | `0 / 83` | Lógica desde cero directo en Node + TS/JS (tipos, decisiones, ciclos, funciones con `return`, módulos, arreglos, objetos, clases y 9 tareas de lógica); **posponer Secc. 7 (Ahorcado en React, `16 lecc.`) al inicio del Bloque 3 (`S11`)** | — |
| `B2-C0c` | S5–S7 | [Gimnasio de Katas JS desde Cero (`12 suites / ~120 ejerc.` + video guía `6h 20m`)](https://www.youtube.com/watch?v=1glVfFxj8a4) | MoureDev (Gratis) | ⬜ Pendiente | `0 / 12` | Resolver a mano en Node 20+ ES6+ (funciones puras con `return`) los 12 archivos `*-exercises.js` de [`mouredev/hello-javascript/Basic`](https://github.com/mouredev/hello-javascript/tree/main/Basic) (`caps. 18, 20, 22, 24, 28, 30, 32, 34, 36, 39, 41, 45`) | — |
| `B2-C1` | S6–S8 | [JavaScript Moderno (`229 lecc.`)](https://cursos.devtalles.com/courses/javascript-moderno) | DevTalles | ⬜ Pendiente | `0 / 229` | `'use strict'`, ES Modules, Vite, Event Loop, asincronía, DOM | — |
| `B2-C2` | S6–S8 | [Módulo 03: JavaScript (`28 clases` + exámenes)](https://www.jscamp.dev/javascript/introduccion-a-javascript) | JSCamp (Gratis) | ⬜ Pendiente | `0 / 28` | Delegación de eventos, `Optional Chaining`, `fetch`, anti-XSS, Web Components | — |
| `B2-C3` | S6–S8 | [Calidad de código JS/TS con ESLint](https://codely.com/cursos/garantiza-la-calidad-de-codigo-en-javascript-y-typescript-con-eslint-7ym8) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B2-C4` | S9–S10 | [TypeScript Moderno (`45 lecc.` + 50 scripts)](https://cursos.devtalles.com/courses/typescript-moderno) | DevTalles | ⬜ Pendiente | `0 / 45` | *No usar Legacy de 115 lecc.* | — |
| `B2-C5` | S9–S10 | [Módulo 08: TypeScript (`18 clases` + exámenes)](https://www.jscamp.dev/typescript/que-es-typescript) | JSCamp (Gratis) | ⬜ Pendiente | `0 / 18` | — | — |
| `B2-C6` | S9–S10 | [De JavaScript a TypeScript](https://codely.com/cursos/de-javascript-a-typescript-nowm) | Codely | ⬜ Pendiente | `0%` | Trilogía TS (1/3) | — |
| `B2-C7` | S9–S10 | [TypeScript Avanzado: Más allá de `any`](https://codely.com/cursos/typescript-avanzado-mas-alla-de-any-reg5) | Codely | ⬜ Pendiente | `0%` | Trilogía TS (2/3) — genéricos, *narrowing*, `satisfies`, Utility Types | — |
| `B2-C8` | S9–S10 | [TypeScript Avanzado: Mejora tu DX](https://codely.com/cursos/typescript-avanzado-mejora-tu-developer-experience-p7en) | Codely | ⬜ Pendiente | `0%` | Trilogía TS (3/3) | — |
| `B2-C9` | S9–S10 | [Estructuras de Datos (`12 lecc.` + `2 ejerc.`, `2h 01m`)](https://www.commitacademy.io/cursos/estructuras-de-datos) | Commit Academy (BettaTech) | ⬜ Pendiente | `0 / 12` | Vectores vs. Listas Enlazadas, Pilas (`Stack`), Colas (`Queue`), Tablas de Hash (`Map`/`Set`), Árboles, `BST`, `Heaps` y Grafos (practicar implementación en TS estricto) | — |
| `B2-C10` | S9–S10 | [Análisis de Algoritmos y Complejidad `Big O` (`13 lecc.` + `6 ejerc.`, `2h 14m`)](https://www.commitacademy.io/cursos/analisis-algoritmos) | Commit Academy (BettaTech) | ⬜ Pendiente | `0 / 13` | *Divide y Vencerás*, Recursividad, Notación Asintótica (`O`, `Ω`, `Θ`) y Algoritmos de Ordenación (`Insertion`, `Merge`, `Heap Sort`) | — |

### Bloque 3 (Semanas 11–19 · `~180–200 h`) — React TS, Estado, Testing UI, Hexagonal Frontend y Next.js

| ID | Sem. | Curso (enlace directo) | Plataforma | Estado | Avance | Notas / Recursos extra | Fin |
|---|---|---|---|---|---|---|---|
| `B3-C1` | S11–S14 | [React: de cero a experto en TS (`452 lecc.`)](https://cursos.devtalles.com/courses/react-de-cero) | DevTalles | ⬜ Pendiente | `0 / 452` | 100% TS (puedes abrir con la Secc. 7 pendiente de `B2-C0b`, Ahorcado en React); *evitar Legacy 520 o v16/17* | — |
| `B3-C2` | S11–S14 | [TanStack Query: estado asíncrono (`83 lecc.`)](https://cursos.devtalles.com/courses/tanstack-query) | DevTalles (Gratis) | ⬜ Pendiente | `0 / 83` | — | — |
| `B3-C3` | S11–S14 | [Zustand: Gestor de estado (`78 lecc.`)](https://cursos.devtalles.com/courses/zustand-gestor-de-estado-para-react) | DevTalles | ⬜ Pendiente | `0 / 78` | Extra gratis (Zustand + rutas): [JSCamp Mód. 05](https://www.jscamp.dev/estado-global-y-react-router/introduccion-a-zustand) | — |
| `B3-C4` | S11–S14 | [Shadcn/ui: Componentes accesibles (`74 lecc.`)](https://cursos.devtalles.com/courses/shadcn-ui) | DevTalles (Gratis) | ⬜ Pendiente | `0 / 74` | Primitivos WAI-ARIA + Tailwind + iconos SVG · Extra gratis: [midulive: SVG → React con SVGR](https://www.youtube.com/watch?v=wVtV8l7FIi0) | — |
| `B3-C5` | S15 | [Testing: Introducción y buenas prácticas](https://codely.com/cursos/testing-introduccion-y-buenas-practicas-o9me) | Codely | ⬜ Pendiente | `0%` | Pirámide de tests, *fakes/stubs/mocks*, *Object Mother* | — |
| `B3-C6` | S15 | [Testing en Frontend](https://codely.com/cursos/testing-en-frontend-odo8) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B3-C7` | S15 | [Arquitectura Hexagonal en Frontend](https://codely.com/cursos/arquitectura-hexagonal-en-frontend-5159) | Codely | ⬜ Pendiente | `0%` | Desacoplar dominio de React para tests ultrarrápidos | — |
| `B3-C8` | S16–S19 | [Next.js App Router (`423 lecc.`)](https://cursos.devtalles.com/courses/nextjs) | DevTalles | ⬜ Pendiente | `0 / 423` | *No usar Legacy PagesRouter* | — |
| `B3-C9` | S16–S19 | [Web Performance (Core Web Vitals)](https://codely.com/cursos/web-performance-u0oh) | Codely | ⬜ Pendiente | `0%` | Optimización de carga y métricas reales | — |
| `B3-C10` | S16–S19 | [Maquetando la web de Codely desde 0](https://codely.com/cursos/maquetando-la-web-de-codely) | Codely | ⏭️ Opcional | `0%` | Iconos SVG en *design system*, Storybook y tests a11y (`Jest Axe`) | — |

### Bloque 4 (Semanas 20–22 · `~60–70 h`) — Modelado de Datos y PostgreSQL de Producción

| ID | Sem. | Curso (enlace directo) | Plataforma | Estado | Avance | Notas / Recursos extra | Fin |
|---|---|---|---|---|---|---|---|
| `B4-C1` | S20–S22 | [SQL de cero con PostgreSQL (`184 lecc.`)](https://cursos.devtalles.com/courses/sql-con-postgres) | DevTalles | ⬜ Pendiente | `0 / 184` | DDL/DML, ER, normalización, `JOIN`s, subconsultas, vistas, transacciones, *triggers*, índices (Docker) | — |
| `B4-C2` | S20–S22 | [Módulo 10: SQL (`22 clases`)](https://www.jscamp.dev/sql/introduccion-a-sql) | JSCamp (Gratis) | ⏭️ Opcional | `0 / 22` | Repaso rápido opcional | — |

### Bloque 5 (Semanas 23–30 · `~160–190 h`) — Node.js, Seguridad, NestJS, Testing E2E, DDD y Microservicios

| ID | Sem. | Curso (enlace directo) | Plataforma | Estado | Avance | Notas / Recursos extra | Fin |
|---|---|---|---|---|---|---|---|
| `B5-C1` | S23–S25 | [Node.js: De cero a experto (`391 lecc.`, vigente)](https://cursos.devtalles.com/courses/nodejs-de-cero-a-experto) | DevTalles | ⬜ Pendiente | `0 / 391` | Clean Arch, REST, Prisma + Postgres/Mongo, WebSockets, webhooks, testing; *no Legacy 287* | — |
| `B5-C2` | S23–S25 | [Node - Auth REST con Clean Architecture (`44 lecc.`)](https://cursos.devtalles.com/courses/node-clean-architecture) | DevTalles | ⬜ Pendiente | `0 / 44` | En TypeScript | — |
| `B5-C3` | S23–S25 | [Auth, Sesiones, Cookies `HttpOnly` y JWT](https://www.youtube.com/watch?v=UqnnhAZxRac) | Midudev (Gratis) | ⬜ Pendiente | `0%` | `bcrypt`, `SameSite`, anti-SQLi, `CORS`, `Zod` · [Repo](https://github.com/midudev/curso-node-js) | — |
| `B5-C4` | S23–S25 | [Módulo 06: Backend Node.js y Express (`32 clases`)](https://www.jscamp.dev/backend-con-nodejs-y-express/que-es-nodejs-y-casos-de-uso) | JSCamp (Gratis) | ⬜ Pendiente | `0 / 32` | Refuerzo práctico de seguridad defensiva | — |
| `B5-C5` | S26–S27 | [NestJS: Backend escalable (`228 lecc.`)](https://cursos.devtalles.com/courses/nest) | DevTalles | ⬜ Pendiente | `0 / 228` | DI, TypeORM/Postgres, DTOs, JWT/RBAC, archivos, OpenAPI/Swagger, deploy | — |
| `B5-C6` | S28 | [NestJS + Testing Unitario y E2E (`123 lecc.`)](https://cursos.devtalles.com/courses/NestJS-Testing) | DevTalles | ⬜ Pendiente | `0 / 123` | — | — |
| `B5-C7` | S28 | [TDD: Test-Driven Development](https://codely.com/cursos/tdd-test-driven-development-uxw9) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B5-C8` | S28 | [Módulo 07: Testing API (`Zod`) y Playwright E2E (`9 clases`)](https://www.jscamp.dev/testing/configuracion-para-crear-tests) | JSCamp (Gratis) | ⬜ Pendiente | `0 / 9` | Clase directa: [Playwright E2E](https://www.jscamp.dev/testing/test-e2e-playwright) | — |
| `B5-C9` | S29–S30 | [Principios SOLID y Clean Code (`70 lecc.`)](https://cursos.devtalles.com/courses/solid-clean-code) | DevTalles | ⬜ Pendiente | `0 / 70` | — | — |
| `B5-C10` | S29–S30 | [Arquitectura Hexagonal](https://codely.com/cursos/arquitectura-hexagonal-t5m4) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B5-C11` | S29–S30 | [DDD en TypeScript: Modelado y Arquitectura](https://codely.com/cursos/ddd-en-typescript-modelado-y-arquitectura-w9e6) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B5-C12` | S29–S30 | [Diseño de Infraestructura: Caché (Redis)](https://codely.com/cursos/diseno-de-infraestructura-cache-c4ch) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B5-C13` | S29–S30 | [Diseño de Infraestructura: Transacciones](https://codely.com/cursos/diseno-de-infraestructura-transacciones-tx4n) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B5-C14` | S29–S30 | [Diseño de Infraestructura: Colas con RabbitMQ](https://codely.com/cursos/diseno-de-infraestructura-rabbitmq-como-cola-de-mensajeria-8r84) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B5-C15` | S29–S30 | [NestJS + Microservicios (`199 lecc.`)](https://cursos.devtalles.com/courses/nestjs-microservicios) | DevTalles | ⬜ Pendiente | `0 / 199` | Mensajería asíncrona, gateways y múltiples bases de datos | — |

### Bloque 6 (Semanas 31–34 · `~80–95 h`) — Docker + VPS HTTPS, CI/CD, Observabilidad, IA con Guardrails y Proyecto Final

| ID | Sem. | Curso (enlace directo) | Plataforma | Estado | Avance | Notas / Recursos extra | Fin |
|---|---|---|---|---|---|---|---|
| `B6-C1` | S31 | [Docker desde CERO + VPS Hardening + Caddy (`2h 55m`)](https://www.youtube.com/watch?v=aYwcDTJdczQ) | Soy Dalto / Est. 219 (Gratis) | ⬜ Pendiente | `00:00:00 / 02:54:39` | Node 24 + Postgres 17, `read_only`/`cap_drop`, Caddy 2 · [Código](https://estudio219.com/?curso=docker) | — |
| `B6-C2` | S31 | [Docker - Guía práctica (`134 lecc.`)](https://cursos.devtalles.com/courses/docker-guia-practica) | DevTalles | ⬜ Pendiente | `0 / 134` | Multi-stage, redes, multi-arch · Opcional: [JSCamp Mód. 13](https://www.jscamp.dev/devops-y-docker/que-es-docker) | — |
| `B6-C3` | S32 | [Integración Continua con GitHub Actions](https://codely.com/cursos/integracion-continua-con-github-actions-xmhl) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B6-C4` | S32 | [Dependabot y seguridad de dependencias](https://codely.com/cursos/dependabot-tu-repo-al-dia-de-forma-segura-y-automatica-d3p3) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B6-C5` | S32 | [Módulo 12: CI/CD con GitHub Actions (`18 clases`)](https://www.jscamp.dev/cicd/que-es-github-actions) | JSCamp (Gratis) | ⬜ Pendiente | `0 / 18` | — | — |
| `B6-C6` | S32 | [Gestión de Logs con Loki y Grafana](https://codely.com/cursos/gestion-de-logs-con-loki-y-grafana-15r2) | Codely | ⬜ Pendiente | `0%` | Observabilidad: logs centralizados | — |
| `B6-C7` | S32 | [Monitoring con Prometheus](https://codely.com/cursos/monitoring-con-prometheus-q7zn) | Codely | ⬜ Pendiente | `0%` | Observabilidad: métricas | — |
| `B6-C8` | S32 | [Arquitectura Limpia en la era de la IA (`97 lecc.`)](https://cursos.devtalles.com/courses/arquitectura-limpia-ai) | DevTalles | ⬜ Pendiente | `0 / 97` | — | — |
| `B6-C9` | S32 | [Agent Harness: De revisar código a revisar outputs](https://codely.com/cursos/agent-harness-de-revisar-codigo-a-revisar-outputs-4g4r) | Codely | ⬜ Pendiente | `0%` | Barreras deterministas para IA | — |
| `B6-C10` | S32 | [Spec-Driven Development con OpenSpec](https://codely.com/cursos/spec-driven-development-con-openspec-0p3n) | Codely | ⬜ Pendiente | `0%` | — | — |
| `B6-C11` | S32 | [Codex (`151 lecc.`)](https://cursos.devtalles.com/courses/codex) *(o [Claude Code, `197 lecc.`](https://cursos.devtalles.com/courses/claude-code-guia-completa))* | DevTalles | ⬜ Pendiente | `0%` | Elegir 1 (agentes, skills, MCP y Spec-Driven Dev) | — |
| `B6-C12` | S32 | [Módulo 09: IA para Developers (`24 clases`)](https://www.jscamp.dev/inteligencia-artificial/que-es-la-ia) | JSCamp (Gratis) | ⬜ Pendiente | `0 / 24` | LLMs, streaming y *rate-limiting* en backend | — |

### Proyectos Hito de Portafolio (Repositorios Independientes · detalle en [`./PROJECT.md`](./PROJECT.md))

| Hito | Semana objetivo | Estado | Repositorio local | URL GitHub / Demo | Revisión Senior |
|---|---|---|---|---|---|
| **Hito 1** — App Web TS Puro + Vite + Tailwind | Semana 10 | ⬜ Pendiente | `..\hito-1-ts-web-app` *(por crear)* | — | Pendiente |
| **Hito 2** — App Frontend/SSR Next.js + Hexagonal + Tests | Semana 19 | ⬜ Pendiente | `..\hito-2-nextjs-frontend-pro` *(por crear)* | — | Pendiente |
| **Hito 3** — SaaS Full Stack Producción (NestJS + Docker + CI/CD) | Semanas 33–34 | ⬜ Pendiente | `..\hito-3-saas-fullstack-produccion` *(por crear)* | — | Pendiente |

---

## 4. Radar de Puntos Débiles y Deuda Técnica (Compartido IA ↔ Asesor Senior)

> Cada vez que una revisión de IA o del asesor senior detecte un error recurrente o una laguna conceptual, se registra aquí hasta demostrar dominio en dos prácticas consecutivas.

| Fecha | Área | Hallazgo / Laguna detectada | Origen | Estado |
|---|---|---|---|---|
| `2026-12-21` | Accesibilidad / ARIA | Vigilar el anti-patrón `role="slider"` en carruseles mostrado en Soy Dalto (`08:11:05`); usar roles ARIA válidos y HTML semántico nativo. | Auditoría previa | 🟡 Vigilar en Bloque 1 |
| `2026-12-21` | HTML / Gráficos | `<svg>` inline accesible (`aria-hidden="true"`, `focusable="false"`, `role="img"`, `<title>`) — cubierto en `B1-C1b`; validar en PRs de `T-B1-01` y `T-B1-02`. | Auditoría previa | 🟡 Validar en `T-B1-01` / `T-B1-02` |
| `2026-12-27` | Lógica / Algoritmia | Punto de partida desde **cero absoluto en lógica de programación**: exigir prueba de escritorio (*Entrada → Proceso → Salida*), funciones puras con `return` (nunca `console.log` como retorno) y cláusulas de guarda en `B2-C0a`–`B2-C0c` antes de tocar el DOM. | Autodiagnóstico usuario | 🟡 Reforzar en `S4–S7` |

---

## 5. Bitácora Breve de Avance

- **`2026-12-27`:** Incorporación de formación base y avanzada en **Lógica de Programación, Estructuras de Datos y Complejidad Algorítmica (`Big O`)** en el Bloque 2 (`B2-C0a` Lógica Booleana/Diagramas, `B2-C0b` DevTalles `Progra-101` Secc. 1–6 en Node/TS, `B2-C0c` Gimnasio de `~120` Katas JS ES6+ de MoureDev, `B2-C9` Estructuras de Datos y `B2-C10` Análisis de Algoritmos en Commit Academy de BettaTech), ampliando el cronograma maestro de **32 a 34 semanas** sin comprimir JavaScript ni TypeScript.

- **`2026-12-21`:** Fusión de `RUTA_MAESTRA_FULLSTACK.md` en `STATE.md` como documento único de guía y control (`1 curso = 1 fila` con todos los enlaces, semanas y notas preservados) y creación de `README.md` raíz. Respaldo histórico original intacto en `artefactos/05_ruta_maestra_fullstack_final.md`.
- **`2026-12-21`:** Inicialización del repositorio `ruta-maestra-fullstack`, separación de auditoría de KeepCoding, arquitectura de memoria con `STATE.md`, `TASK.md` y `./practicas/`, y asignación de primera práctica `T-B1-01`. Línea base: Mes 1 de Lexpin cerrado (Internet/HTTP + Bash) y hora `06:00:00` en HTML/CSS de Soy Dalto.
