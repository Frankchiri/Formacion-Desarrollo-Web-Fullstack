# Investigación y Análisis Profundo: ¿Cuenta EDteam (`https://ed.team/`) con toda la formación necesaria para ser Desarrollador Web Full Stack?

> **Fecha de auditoría en vivo:** 21 de diciembre de 2026  
> **Alcance verificado directamente:** Catálogo completo en `https://ed.team/cursos` (324 entradas), `https://ed.team/escuelas` (14 escuelas), `https://ed.team/rutas` (43 rutas oficiales), temarios y metadatos de más de 120 cursos y los 30 talleres (`WORKSHOP`), `https://ed.team/premium`, `https://ed.team/cursos/gratis`, `https://ed.team/conferencias`, `https://ed.team/edcamp`, `https://ed.team/trabajos`, `https://ed.team/blog/que-debes-aprender-para-ser-full-stack-guia-completa` (48 enlaces internos probados), `https://ayuda.ed.team` (artículos de certificación, soporte y reembolsos), 178 repositorios públicos en `https://github.com/edteamlat`, y reseñas de estudiantes (embebidas en cursos y comunidades externas).

---

## 1. Veredicto Ejecutivo

**Respuesta directa: NO, EDteam no cuenta con toda la formación necesaria para convertirse de cero en un Desarrollador Web Full Stack competitivo y listo para producción.**

EDteam ofrece una biblioteca en español a un costo razonable con buena claridad didáctica introductoria y dos fortalezas destacadas: un ecosistema **Angular + Java/Spring Boot** notablemente sólido (y opciones aceptables de nivel intermedio en **PHP/Laravel** y **Python/Django**) y un catálogo muy actualizado de **IA aplicada y agentes (2025–2026)**. Sin embargo, **no es autosuficiente** para formarse como Full Stack —y falla de manera especialmente pronunciada en el stack más demandado del mercado (**JavaScript/TypeScript + React/Next.js + Node.js/NestJS**)— debido a **5 deficiencias estructurales verificadas**:

1. **Inexistencia de una Escuela o Ruta Full Stack + guía oficial con 25% de enlaces rotos:** Ninguna de las 14 escuelas ni de las 43 rutas es Full Stack. Su artículo guía oficial (`/blog/que-debes-aprender-para-ser-full-stack-guia-completa`) afirma que no existe una ruta única, pero **12 de sus 48 enlaces internos (25,0%) están muertos** (incluyendo `/fullstack`, `/cursos/graphql`, `/cursos/ruby`, `/cursos/rails` y slugs antiguos sin redirección 301). El único curso con "Full Stack" en el título (`fullstack-ia`, nov 2025, 3 h 55 m, nivel `BEGIN`, huérfano) es un taller exprés para prototipar un MVP con Cursor + Supabase + OpenAI, no una formación de ingeniería Full Stack.
2. **Brechas técnicas críticas en competencias obligatorias (agravadas por purga de cursos):**
   - `CSS desde cero (2024)` termina en tipografía básica y contiene **0 clases de Flexbox, 0 de CSS Grid, 0 de `position` y 0 de Media Queries / Responsive Design** (los cursos históricos `/cursos/flexbox`, `/cursos/css-grid`, `/cursos/rwd` y `/cursos/sass` fueron retirados sin reemplazo y devuelven *"Curso no encontrado"*).
   - `JavaScript desde cero` (agosto 2020) y `js-dom` (2023) tienen **0 clases de `Promises`, `async/await`, `fetch` o ES Modules**. En toda la auditoría de temarios JS hay **0 clases dedicadas a `async/await` en JavaScript**; el único curso con `Promises`/`Fetch`/`Axios` (`ajax`, 2022) está **huérfano**.
   - **0 cobertura dedicada** en **Accesibilidad web (WCAG/ARIA)**, **testing moderno de componentes React (Vitest / React Testing Library)**, **ORMs modernos JS/TS (Prisma / Drizzle)**, **MongoDB/NoSQL dedicado** (pese a que la ruta `/backend/db` promete *"SQL y NoSQL"*), **Redis para caché/sesiones/rate-limiting**, **GraphQL moderno / tRPC**, **Seguridad Web defensiva para desarrolladores (OWASP Top 10 / OAuth2-OIDC desde código)**, **`pytest`** y **Observabilidad práctica (Prometheus, Grafana, Loki, OpenTelemetry, Sentry)**.
3. **Obsolescencia fuerte en rutas JS/React/Node + giro extremo hacia micro-cursos de IA:** Al unir las 7 rutas oficiales para Full Stack JS/React/Node, **entre el 63,4% y el 66,7% de los cursos** (26/41; o 26/39 excluyendo Angular/Vue) se publicaron en **2022 o antes**. Mientras tanto, en **2026**, el **83,6% de los lanzamientos (46/55)** son explícitamente temáticos de IA —y **89,1% (49/55)** integran IA/prompts/agentes; **100% (40/40)** desde el 30 de abril de 2026 hasta enero de 2027—, la duración promedio por curso cayó un **48,2%** (de **5,48 h** en 2024 a **2,84 h** en 2026), se publicaron **0 talleres (`WORKSHOP`)** desde julio de 2025 y **0 cursos de nivel avanzado (`HIGH`)** en todo 2026.
4. **Fragmentación severa del catálogo y fallos de control de calidad:** **89 de los 324 ítems (27,5%) son huérfanos** fuera de las 43 rutas (80 cursos activos quedan completamente invisibles al navegar por *Escuelas → Rutas*), dejando escondidas piezas clave como `nest`, `microservicios-nest`, `apis-nodejs`, `arquitectura-hexagonal`, `supabase`, `jwt`, `ajax`, `websockets`, `deploy`, `github-actions`, `terraform`, `azure`, `cypress`, `tdd`, `solid`, `ddd` y `fullstack-ia`. Además, existen defectos activos en el catálogo: **2 ítems listados en `/cursos` están rotos** (`chatgpt-2025` y `claude-code-2025` devuelven *"Curso no encontrado"*), el Módulo 6 de `react` (2026) promete *"Formularios y publicación"* pero contiene **0 clases de formularios**, y la lección `2.5` de `next` (2026) registra duración `00:00:00`.
5. **Ausencia de práctica evaluada, mentoría y empleabilidad — contrastada por las propias vacantes de EDteam:** Solo **4,9% (16 cursos)** son nivel `HIGH` (68,8% de 2017–2022). No hay *code reviews*, mentorías, sandbox de código ni exámenes interactivos (`EDquiz` es un video pregrabado de repaso de 3–11 min y el certificado se emite solo por reproducir videos y calificar el curso). `/trabajos` es solo reclutamiento interno —y revela una contradicción elocuente: la propia vacante de EDteam para ***Desarrollador fullstack (con IA)*** (15 dic 2026) exige explícitamente **"No vibecoders"**, **Go, TypeScript, React, SQL** y desea **Redis**, mientras su vacante ***DevOps*** exige **Grafana, Loki, ArgoCD, GitLab y Kubernetes** y desea **Terraform**. Es decir, **ni siquiera el estándar de contratación interno de EDteam está cubierto de forma integrada en sus rutas**.

> [!IMPORTANT]
> **Resumen de criterio:** EDteam sirve como **biblioteca complementaria en español** (especialmente si te enfocas en **Angular + Java/Spring Boot** o si ya dominas fundamentos y quieres actualizarte en flujos con IA/agentes), pero **no** reemplaza una formación Full Stack completa. Usarla como única fuente deja lagunas críticas en CSS, JS moderno, seguridad, testing frontend, persistencia/caché y observabilidad.

---

## 2. Radiografía Cuantitativa del Catálogo y Estructura de la Plataforma

### 2.1 Escuelas, Rutas y Cursos Huérfanos

`https://ed.team/escuelas` organiza la plataforma en **14 escuelas** (5 destacadas y 9 adicionales) que se corresponden 1-a-1 con las **43 rutas oficiales** de `https://ed.team/rutas`:

| Métrica del catálogo | Valor verificado | Impacto para un aspirante Full Stack |
|---|---|---|
| **Entradas listadas en `/cursos`** | **324** (294 `COURSE` + 30 `WORKSHOP`) | **320 publicados y accesibles**, **2 próximos** (`claude-code` 24/12/2026 y `marketing-ia` 05/01/2027) y **2 rotos** (`chatgpt-2025` y `claude-code-2025`, soft-404). |
| **Cursos gratuitos (`/cursos/gratis`)** | **9 cursos** (`web`, `api-rest`, `poo`, `tdd`, `terminal-linux`, `vim`, `markdown`, `tecnologia-computadoras`, `tecnologia-programacion-2022`) | **0 cursos gratis** de HTML, CSS, JS, React, Node, SQL o Git (solo primer módulo de muestra en cursos pagos). |
| **Escuelas / Rutas oficiales** | **14 escuelas / 43 rutas** (**0 Full Stack**) | El estudiante debe ensamblar manualmente rutas de 4–5 escuelas (`/programacion`, `/frontend`, `/backend`, `/devops`, `/ia`). |
| **Cursos en ruta vs. Huérfanos** | **235 (72,5%) en ruta** \| **89 (27,5%) huérfanos** | De los 89 huérfanos (85 accesibles + 2 próximos + 2 rotos), solo 5 aparecen como electivos sueltos (`chrome-devtools`, `pwa`, `firebase`, `deploy`, `lenguaje-r`); **80 cursos activos son invisibles** navegando por Escuelas/Rutas. |
| **Distribución por nivel** | **BEGIN: 181 (55,9%)** \| **INTERMEDIATE: 127 (39,2%)** \| **HIGH: 16 (4,9%)** | **11 de 16 cursos `HIGH` (68,8%) son de 2017–2022**; **0 en 2026**; solo **1** curso `HIGH` web/backend en 2024–2026 (`arquitectura-hexagonal`, may 2025, huérfano). |
| **Talleres prácticos (`WORKSHOP`)** | **30 totales** (18 en ruta + 12 huérfanos) | **0 talleres publicados desde el 31/07/2025** (`angular-ssr`). |

*Nota sobre comunidades por escuela:* Aunque técnicamente existen las 14 URLs `/<escuela>/comunidad`, solo **8 escuelas** la enlazan desde su portada con actividad pública; las otras **6** —entre ellas **`/frontend`** y **`/ciberseguridad`**— no enlazan la pestaña y no muestran publicaciones públicas.

### 2.2 Evolución Histórica, Caída de Duración y Giro Extremo hacia IA (2017–2027)

```mermaid
xychart-beta
    title "Duración promedio de cursos publicados en EDteam (horas, 2020–2026)"
    x-axis [2020, 2021, 2022, 2023, 2024, 2025, 2026]
    y-axis "Horas promedio" 0 --> 6.5
    bar [5.86, 5.12, 4.71, 5.38, 5.48, 4.00, 2.84]
```

| Año | Total listado | Publicados | Duración promedio | Horas totales | % enfoque/integración IA |
|---|---:|---:|---:|---:|---:|
| 2017–2019 | 15 | 15 | 4,90 h | 73,5 h | 0,0% |
| 2020 | 24 | 24 | 5,86 h | 140,6 h | 0,0% |
| 2021 | 50 | 50 | 5,12 h | 256,1 h | 4,0%–6,0% |
| 2022 | 49 | 49 | 4,71 h | 230,9 h | 0,0% |
| 2023 | 41 | 41 | 5,38 h | 220,8 h | 2,4% |
| 2024 | 46 | 46 | **5,48 h** | 251,9 h | 8,7%–13,0% |
| 2025 | 43 | 43 | 4,00 h | 172,2 h | **44,2%–55,8%** |
| 2026 | 55 | 54 | **2,84 h** | 153,2 h | **83,6% explícito / 89,1% total** |
| 2027 *(próximo)* | 1 | 0 | — | — | 100,0% |

Entre 2024 y 2026 la duración media se contrajo un **48,2%** (de 5,48 h a 2,84 h). Solo **6 de los 55 lanzamientos de 2026** son ajenos a la IA (diseño Affinity ×2, Community Manager, explotación Windows, Power Apps, AppSheet). Desde el **30 de abril de 2026 hasta enero de 2027**, **40 de 40 lanzamientos (100%)** giran alrededor de IA o agentes.

### 2.3 Evidencia en Código Fuente (`https://github.com/edteamlat`)

La auditoría de los **178 repositorios públicos** de `edteamlat` muestra un catálogo **"a dos velocidades"** donde el código queda congelado en la fecha de grabación del curso sin mantenimiento posterior:

- **Distribución por último *push*:** 2017–2019 (7), 2020 (18), 2021 (27), 2022 (40), 2023 (23), 2024 (28), 2025 (18), 2026 (17 — casi todos de IA/agentes).
- **Código muy vigente (2024–2026):**
  - `edevents` (abr 2026, curso `next`): `next 16.2.3`, `react 19.2.4`, `tailwindcss ^4`, `typescript ^5`, `@supabase/ssr ^0.10.2`.
  - `edteam-architecture-with-ai` (sep 2026, curso `arquitectura`) y `edteam-modernize-legacy-code-with-ai` (nov 2026, curso `legacy`): **Java 21 + Spring Boot 3.5.7 / 3.2 + Flyway + Redis + RabbitMQ + Testcontainers + Actuator/Micrometer/Prometheus/OpenTelemetry**.
  - `angular-reactive-course` (nov 2024): **Angular 18.0 + RxJS 7.8**.
  - `nodejs-project` (jul 2023): Express 4.18, Mongoose 7.3, `bcrypt`, JWT, Socket.IO, Supertest y `node --test`.
- **Código congelado y desactualizado (2021–2022):**
  - `curso-tailwind-css-desde-cero` (ene 2022): **Tailwind CSS 3.0.0 + Vite 2.7.1**.
  - `edteam-curso-express-desde-cero-2021` (mar 2021), `react-desde-cero` (jun 2022), `fastapi-mongodb-crud` (abr 2022), `sql` (jun 2021): sin actualizaciones desde hace 4–5 años.

---

## 3. Matriz de Cobertura contra las 11 Competencias del Desarrollador Full Stack Moderno

| # | Competencia Full Stack | Cobertura en EDteam | Cursos en Ruta (año, dur.) | Cursos Huérfanos clave (año, dur.) | Diagnóstico y brechas concretas |
|---|---|---|---|---|---|
| **1** | **HTML5, CSS Moderno, Layout y Accesibilidad** | **Crítica / Incompleta** | `html` (2023, 7h30, 4.79), `css` (2024, 6h49, 4.76), `tailwind` (2022, 7h21), `tailwind-clon` (WS 2023, 6h36), `pagina-web` (WS 2020, 4h18), `css-animaciones` (2017), `svg` (2017) | `chrome-devtools` (2024), `pwa` (2020), `npm` (2025, Vite M2) | **Brecha crítica:** `css` (2024) tiene **0 clases de Flexbox, CSS Grid, Positioning y Media Queries/Responsive** (cursos antiguos retirados → 404). El único módulo sistemático de responsive está en `tailwind` (2022, Tailwind v3.0). **0 cobertura de accesibilidad (WCAG/ARIA)** en los 324 ítems. |
| **2** | **JavaScript Moderno y TypeScript** | **Débil / Obsoleta** | `javascript` (**2020**, 7h43, 4.74), `js-poo` (**2019**, 3h45), `js-dom` (2023, 5h41), `codigo-estandarizado-js` (2022), `typescript` (2022, 3h15, **3.98**) | `ajax` (2022, 2h34, 4.78), `estructuras-datos` (2025), `regex` (2021) | **Brecha crítica:** En ruta no existen `Promises`, `async/await`, `fetch` ni ES Modules; `ajax` (huérfano) cubre `Promises`/`Fetch`/`Axios`, pero hay **0 clases dedicadas a `async/await` en JS** en toda la plataforma. `typescript` (3.98) es corto, antiguo, no figura en `frontend/react` ni `backend/javascript` y no cubre Zod ni tipado full-stack estricto. |
| **3** | **Frameworks Frontend, Estado y SSR** | **Parcial-Buena** *(desigual)* | **Angular:** `angular` (2024), `angular-avanzado` (2024), `angular-ssr` (2025). **React/Next:** `react` (2026, 5h13), `estado-react` (2026, 2h35), `next` (2026, 4h02), `react-formularios` (2021), `react-hooks` (2022). **Vue:** `vuejs` (2023), `pinia` (2024), `nuxt` (2024). `astro` (2024). | `gestion-reactiva` (RxJS 2024, 4.89), `astro-portafolio` (2025), `vue-typescript` (2023), `nuxt-gemini` (2024), `ecommerce-react` (2022) | **Angular es excelente.** React/Next 2026 moderniza conceptos (Zustand, TanStack Query, App Router, Server Actions, Next 16/React 19), pero es muy breve (**11h 50m** en total), abusa de scaffolding IA y tiene errores editoriales (`react` M6 promete formularios con **0 clases** del tema; `next` clase `2.5` dura `00:00:00`). **0 Svelte/Solid/Remix.** |
| **4** | **Backend, APIs, Mensajería y Tiempo Real** | **Parcial** *(fuerte en Java; fragmentada en Node)* | `api-rest` (2020, 55m), `nodejs` (2023, 4h15), `express` (**2021**, 4h04), `mern` (**2021** — único con GraphQL/Apollo), `microservicios-java` (2023), `apis-django` (2023), `apis-python` (FastAPI 2022, 3h02), `apis-laravel` (2023), `api-go` (2020), `puntonet` (2026, 3h33) | `nest` (2024, 6h49), `microservicios-nest` (2024, 6h27: TCP, Redis Pub/Sub, MQTT, NATS, RabbitMQ, gRPC), `apis-nodejs` (2022), `websockets` (2022), `supabase` (2025), `firebase` (2023), `postman` (2021), `spring-boot` reactivo (2024) | Todo el backend JS/TS moderno (`nest`, `microservicios-nest`, `supabase`, `websockets`, `apis-nodejs`) está **huérfano**. Hay **0 cursos dedicados o modernos de GraphQL** y **0 de tRPC**. `microservicios-nest` cubre RabbitMQ, Redis Pub/Sub y gRPC, pero queda oculto fuera de rutas. |
| **5** | **Bases de Datos (SQL, NoSQL, ORMs y Caché)** | **Parcial-Débil** | `/backend/db`: `sql` (2021), `database-design` (2018), `mysql` (2020), `postgresql` (2023, 7h39), `sql-server` (2022), `oracle` (2022); `db-java` (Spring Data JPA, 2023); `db-aws` (RDS/DynamoDB, 2024) | `supabase` (PG/migraciones/RLS, 2025), `firebase` (Firestore, 2023), `nest` (TypeORM + 33m MongoDB, 2024), `apis-nodejs` (MongoDB CRUD, 2022) | SQL relacional aceptable (`postgresql` 2023 destaca), pero **`/backend/db` promete *"SQL y NoSQL"* y es 100% SQL** (83,3% de 2018–2022). **0 cursos dedicados de MongoDB/NoSQL**, **0 de Prisma/Drizzle**, **0 de tuning SQL (`EXPLAIN ANALYZE`)** y **0 de Redis como caché HTTP/sesiones/rate-limiting** (solo Redis como broker Pub/Sub en `microservicios-nest` y en el repo Java de `arquitectura`). |
| **6** | **Arquitectura de Software y Patrones** | **Parcial-Buena** *(dispersa)* | `patrones-i/ii/iii` (**2018**), `arquitectura-eventos` (2024, Java), `arquitectura` (2026-10, 3h13, Java 21/Spring con IA), `legacy` (2026-11, 2h22, Java 21/Spring con IA) | `arquitectura-hexagonal` (Node.js, 2025, `HIGH`, 4h01), `arquitectura-limpia` (2025, 38m), `solid` (2023), `ddd` (2023, **3.84**), `microservicios` (2021) | Material interesante, pero los pilares prácticos (`solid`, `ddd`, `arquitectura-hexagonal`) son **huérfanos** y las actualizaciones 2026 de `/backend/fundamentos` (`arquitectura`, `legacy`) son breves, apoyadas en prompts de IA y centradas en Java/Spring Boot. |
| **7** | **Seguridad Web Defensiva (AppSec y Auth)** | **Crítica / Deficiente** | `pentesting` (2022), `pentesting-avanzado` (2022, ofensivo), `ciberseguridad` (2026), `pentesting-ia` (2026-12, 2h19, SQLi/XSS/IDOR ofensivo + 9m mitigación), `devsecops` (2026), `express` M5 (2021, 28m cookies/sesiones), `apis-spring-angular` (JWT/CORS) | `jwt` (2023, 1h10), `supabase` (OAuth/RLS, 2025) | **Brecha severa:** No existe un curso defensivo de AppSec web para desarrolladores que cubra desde código **OWASP Top 10**, implementación propia de **OAuth 2.0 / OIDC / PKCE**, cookies `HttpOnly` + `SameSite` + CSRF, headers CSP, sanitización XSS, gestión de secretos y rate limiting. |
| **8** | **Testing Automatizado** | **Parcial** *(fuerte en Java; débil en React/Python)* | `/programacion/testing` (5h42): `testing` (2021), `qa` (2026, 1h44), `playwright` (2026, 2h08, 4.59). Stack: `unit-testing-java` + `int-testing-java` + `testing-java` (2024), `testing-laravel` (`HIGH`, 2023), `testing-vue` (2022), `go-test` (2020), `testing-js` (2021, Jest/Mocha), `nodejs` M7 (`node:test`, 34m), `express` M6 (39m) | `cypress` (2023, 4h27), `jmeter` (2024), `tdd` (2023, 47m en Go), `arquitectura-hexagonal` (Testcontainers + Supertest) | Excelente pirámide en **Java** (JUnit, Mockito, WireMock, Testcontainers, E2E) y buen E2E moderno con `playwright` (2026). Sin embargo: **0 Vitest**, **0 React Testing Library**, **0 testing en NestJS** y **0 `pytest`**. |
| **9** | **DevOps, Cloud, CI/CD, IaC y Observabilidad** | **Buena en Docker/AWS; Crítica en Observabilidad** | `/devops` (19 cursos, 121,6 h): `git` (2023), `docker` (2024), `kubernetes` (2024), `ansible` (2024), 8 cursos AWS (`aws` 2023, `ec2`, `db-aws`, etc.), `ci-cd` (GitLab 2020), `jenkins-circleci` (2024), `ci-cd-azure` (2024), `devsecops` (2026), `platform-engineering` (2026), `servidores` (**2018**) | `deploy` (2023, 5h), `github-actions` (2025, 2h23), `terraform` (2025, 5h28, **4.82**), `azure` (2025), `github` (2022), `gitlab` (2022), `gcp` (2021) | Buena base Docker/K8s/AWS, pero **`deploy`, `github-actions`, `terraform`, `azure` y `github` son huérfanos**. `servidores` data de **2018** (sin curso moderno de Nginx/Caddy para contenedores). **0 cursos dedicados de Observabilidad** (Prometheus, Grafana, Loki, OpenTelemetry, Sentry), solo menciones breves de minutos en `arquitectura`/`legacy`/`devsecops`. |
| **10** | **Práctica Integradora, Evaluación y Empleabilidad** | **Crítica / Débil** | Talleres integradores: `apis-spring-angular` (2024), `django-ecommerce` (2023), `laravel-aplicacion` (2024), `mern` (**2021**), `vibecoding` (2025) | `fullstack-ia` (2025, 3h55), `ecommerce-go` + `ecommerce-react` (2022), `astro-portafolio` (2025) | Sin ruta Full Stack ni proyecto *capstone* evaluado; `EDquiz` es solo un video pregrabado; sin *code reviews*, sin mentoría, sin bolsa de empleo (`/trabajos` es solo interno) y certificados sin valor acreditativo técnico. |
| **11** | **IA aplicada al desarrollo** | **Fuerte / Diferenciador** | `/ia/programadores` (12 cursos: `sdd`, `cursor`, `opencode`, `codex`, `mcp`, `skills-rules`, `rag`, `openai-claude`, `vibecoding`, `eve`, `openclaw`, `github-copilot`), `/ia/arquitecto-de-agentes` (9 cursos: `spring-ai`, `adk`, `loop-graph`, `docker-mcp`, `mcp-langchain`, etc.) | `claude-code` (próximo 24/12/2026), `fullstack-ia`, `n8n`, `langchain` | Principal ventaja competitiva 2025–2026, pero **opera como multiplicador para desarrolladores que ya dominan ingeniería web**, no como sustituto de los fundamentos ausentes. |

---

## 4. Evaluación por Ecosistema Full Stack

| Stack Full Stack | Veredicto en EDteam | Fortalezas reales | Debilidades y cursos huérfanos obligatorios |
|---|---|---|---|
| **Angular + Java / Spring Boot** | **El más sólido y coherente** *(~95+ h combinadas)* | Única ruta frontend profunda y moderna (`angular` 2024, `angular-avanzado` 2024, `angular-ssr` 2025, `apis-spring-angular` 2024) combinada con un backend enterprise actualizado (`java` 2024, JPA, microservicios, eventos, **pirámide completa de testing** con Testcontainers/WireMock, `spring-ai`, `arquitectura` y `legacy` 2026 en Java 21/Spring Boot 3.5). | `apis-spring-angular` falta en `/backend/java` (y alumnos reportan código ya pre-escrito). Siguen faltando Flexbox/CSS Grid, accesibilidad, un curso base clásico de Spring Boot MVC y observabilidad práctica. Rescatar huérfanos: `gestion-reactiva` (RxJS), `spring-boot` reactivo, `java-concurrencia`. |
| **PHP / Laravel** | **Sólido en monolito intermedio** *(~41 h)* | Cohesión docente (PHP 8, Laravel, `app-laravel`, `laravel-aplicacion` en Laravel 11, `apis-laravel`, `testing-laravel` nivel `HIGH` y `eventos-laravel` 2025 huérfano). | Curso base `laravel` sigue en versión 2022; sin Livewire/Inertia para Full Stack moderno ni despliegue/CI-CD específico; arrastra las brechas de CSS/JS y AppSec. |
| **Python (Django / FastAPI)** | **Intermedio aceptable, congelado desde 2023** *(~52 h)* | `django` + `django-ecommerce` (incluye Docker Compose y DigitalOcean) + `apis-django` (DRF) + `flask` + `apis-python` (FastAPI). | **0 cursos web Python en 2025–2026**; FastAPI es de 2022 (3 h); **0 `pytest`**, sin SQLAlchemy 2.0/Alembic, sin Celery/colas ni taller desacoplado Python + SPA. |
| **JS/TS + React/Next + Node/Nest** | **Muy fragmentado y con brechas críticas** *(63,4%–66,7% ≤2022 en rutas)* | Renovación 2026 en `react` (React 19), `estado-react` (Zustand + TanStack Query) y `next` (Next 16 App Router/Server Actions/Supabase SSR). Buenos cursos **huérfanos** en backend (`nest`, `microservicios-nest`, `arquitectura-hexagonal`, `supabase`, `jwt`). | Ruta oficial `/backend/javascript` anclada en 2020–2021 (`express` y `mern` con CRA/React 17/Heroku). Faltan Flexbox/Grid/Responsive CSS, `async/await` JS, TypeScript serio (3.98), Vitest/RTL, Prisma/Drizzle, Redis caché, AppSec defensivo y proyecto integrador moderno (los de `ecommerce-go/react` son de 2022 y huérfanos; `fullstack-ia` dura 3h 55m y delega backend a Supabase + Cursor). |
| **Go** | **Estancado en 2020–2022** *(87,5% ≤2022)* | Excelentes valoraciones docentes (`api-go` 4.78, `go-concurrency` 4.85, `ecommerce-go` 4.84 huérfano). | Catálogo web congelado antes de genéricos modernos, `slog` y mejoras de `net/http` de Go 1.22+. |
| **C# / .NET** | **Insuficiente** *(2 cursos, 8 h totales)* | Toca .NET 10 / Blazor / EF Core en `puntonet` (feb 2026, 3h 33m, r:4.17). | Imposible formarse como Full Stack .NET en 8 horas sin Identity/auth real, testing (`xUnit`), arquitectura ni despliegue. |

---

## 5. Análisis de `fullstack-ia`, Talleres, Eventos, Modelo Pedagógico, Precios y Reputación

### 5.1 ¿Sirven `fullstack-ia`, los 30 `WORKSHOP`, `/conferencias` o `/edcamp` para cerrar las brechas?
- **`/cursos/fullstack-ia` (nov 2025, 3 h 55 m, huérfano, 4.72):** Grabación de taller presencial enfocada en construir un MVP SaaS con Next.js + Supabase + Cursor + OpenAI + Vercel/PayPal. Útil para prototipar rápido si ya sabes programar; insuficiente como formación de ingeniería Full Stack (no enseña diseño de APIs propias, ORMs, testing, AppSec ni CI/CD).
- **Los 30 `WORKSHOP`:** Solo destacan como integradores Full Stack `apis-spring-angular` (2024), `django-ecommerce` (2023), `laravel-aplicacion` (2024), `vibecoding` (2025, con Cursor) y la pareja huérfana de 2022 `ecommerce-go` + `ecommerce-react`. Ninguno cubre las brechas críticas de Flexbox/Grid, `async/await`, accesibilidad, RTL/Vitest, AppSec ni observabilidad. No se publica ningún taller nuevo desde julio de 2025.
- **`/conferencias` y `/edcamp`:** `/conferencias` sigue con texto de 2023 y aclara que **no incluye clases ni talleres de programación**; **EDcamp XI Bogotá 2026** (pago aparte) fue **100% temático de IA** (0 sesiones de ingeniería Full Stack tradicional).

### 5.2 Modelo Pedagógico, Evaluación, Soporte y Precios Reales

| Dimensión | Evidencia verificada en `ed.team` y `ayuda.ed.team` |
|---|---|
| **Formato y evaluación** | 100% videos pregrabados bajo demanda + asistente IA (`ChatEDT`/Edy). Sin IDE ni verificación automática de código. `EDquiz` **no es un examen interactivo bloqueante**, sino una lección en video pregrabado de repaso (3–11 min). |
| **Certificación** | `ayuda.ed.team/article/12` y `article/128`: se obtiene solo viendo el 100% de las clases y calificando el curso. `article/82` declara textualmente: *"Los certificados que ofrecemos en EDteam validan que viste el curso hasta el final y funcionan como un elemento motivador, pero solo eso."* |
| **Soporte y mentoría** | `/premium` FAQ: *"No podemos asegurarte que el profesor responderá siempre"* y *"nuestros profesores no ofrecen asesorías personalizadas"*. `article/74`: *"Los profesores no tienen ningún tipo de obligación en responder estas preguntas."* Sin *code reviews* humanos ni bolsa de empleo. |
| **Precios verificados (USD)** | **Regular fuera de campaña (`stage: "off"` en JSON de `/premium`):** **\$30 USD/mes**, **\$180 USD/6 meses**, **\$240 USD/año** (muestra \$360 tachado como precio mensualizado base). **Campaña Navidad dic 2026:** **\$20 USD/mes**, **\$120 USD/6 meses**, **\$180 USD/año** (\$15/mes). **Compra individual vitalicia:** ~\$10–\$56 USD regular (~\$6–\$34 USD promo), sin incluir futuras actualizaciones (`article/115`). |
| **Políticas restrictivas** | **Sin reembolsos por insatisfacción** (`article/13`: solo cobro doble, caída >24 h o sobrepago como saldo). Al vencer Premium pierdes acceso incluso a cursos completados (`article/73`). Límite diario de videos: 10 gratis / 100 comprados / 200 Premium (`article/31`). |

### 5.3 Reseñas de Estudiantes y Percepción Externa (2024–2026)

- **Comunidades externas (`r/programacion`, `r/devsarg`, `r/taquerosprogramadores`):** Reconocen la claridad didáctica en español para dar los primeros pasos y la ventaja de comprar cursos vitalicios sueltos. Sin embargo, critican el techo introductorio/intermedio, la desigualdad entre docentes, el envejecimiento de varios cursos, el valor nulo de los certificados para empleabilidad y la polarización causada por el giro "AI First" de 2025–2026. *(En Trustpilot solo existen 4 reseñas no representativas.)*
- **Reseñas textuales extraídas directamente de páginas de cursos en `ed.team`:** Confirman el diagnóstico técnico:
  - `typescript` (3.98 / 317 val.): alumnos señalan que es *"una vista general"* que obliga a buscar documentación externa y un proyecto final acelerado.
  - `ddd` (3.84): quejas por falta de profundidad práctica en entidades, Value Objects y agregados.
  - `apis-spring-angular` (4.35): buen contenido pero gran parte del código ya viene escrito y solo se explica.
  - `github-copilot` (4.19) y `vibecoding` (4.57): reportes de ejemplos demasiado simples o exceso de relleno; incluso reseñas positivas de `next` (4.75) y `sdd` (4.51) los describen como introductorios y piden un proyecto real de continuación.

---

## 6. Balance frente a Alternativas de Referencia (¿Basta EDteam por sí sola?)

| Alternativa | Costo aprox. (2026) | Qué cubre de las brechas críticas de EDteam | Dónde supera a EDteam vs. ventaja de EDteam |
|---|---|---|---|
| **Full Stack Open** (Univ. de Helsinki) | **\$0 USD** (open source, texto + ejercicios obligatorios en GitHub) | Ruta única y cohesiva: React moderno, Node/Express, MongoDB + PostgreSQL, TypeScript en React+Node, GraphQL, testing backend (`Jest`/`Supertest`) y frontend (`RTL`/`Playwright`/`Cypress`), GitHub Actions y Docker. | Supera ampliamente a EDteam en rigor técnico, cohesión JS/TS y práctica evaluada obligatoria. *Ventaja EDteam:* video guiado en español, Java/Angular/Laravel y agentes IA 2026. |
| **The Odin Project** | **\$0 USD** (inglés, proyectos grandes desde cero) | Flexbox, CSS Grid, Responsive, Accesibilidad, JS moderno (`async/await`, módulos), React + Vitest + React Testing Library, Node/Express + PostgreSQL/Prisma + Auth y portafolio real sin *tutorial hell*. | Supera a EDteam en fundamentos frontend, testing React moderno y autonomía de portafolio. *Ventaja EDteam:* idioma español y rutas enterprise (Java/Spring, Angular, AWS). |
| **DevTalles** (Fernando Herrera) | **~\$18 USD/mes** o **~\$198 USD/año** PRO (o cursos vitalicios) | Profundidad extensa (20–40 h por curso) en TypeScript sólido, React, Next.js, Angular, Node.js, NestJS, Docker y testing en español. | Supera a EDteam en profundidad, duración práctica y actualización del stack JS/TS/Nest/Next a precio anual competitivo frente a los \$240/año regulares de EDteam. *Ventaja EDteam:* mayor variedad fuera de JS/TS (Java, Go, AWS, IA/agentes). |
| **Platzi / Código Facilito** | Suscripción anual / bootcamps | Rutas explícitas de Desarrollo Web / Full Stack, exámenes interactivos (Platzi) o bootcamps en vivo con proyectos (Código Facilito). | Superan a EDteam en estructura explícita Full Stack y mecanismos de evaluación. *Ventaja EDteam:* compra de cursos sueltos sin suscripción y fuerte catálogo de agentes IA 2026. |

---

## 7. Recomendación Práctica: Cómo Aprovechar EDteam (y Qué Cubrir Fuera)

### Cuándo **NO** conviene depender de EDteam
- Si empiezas desde cero en **JS/React/Node** siguiendo pasivamente sus rutas oficiales (te faltarán piezas obligatorias de CSS, JS moderno, TS, testing frontend, ORM, seguridad y observabilidad).
- Si buscas formación en **C# / .NET** (8 h) o **Go moderno** (87,5% ≤2022).
- Si necesitas **mentoría humana, *code reviews*, práctica obligatoria evaluada o bolsa de empleo**.

### Cuándo **SÍ** aporta valor (y cómo armar tu plan si decides usarla)

1. **Si eliges Angular + Java/Spring Boot (la mejor apuesta dentro de EDteam):**
   - **Dentro de EDteam:** `html` → `git` → `/backend/db` (`database-design`, `sql`, `postgresql`) → `/frontend/angular` (`angular`, `angular-avanzado`, `angular-ssr`, `apis-spring-angular`) + huérfano `gestion-reactiva` → `/backend/java` (completo salvo `java-cashbox`) + `arquitectura` y `legacy` (2026) → `docker` + huérfanos `github-actions`, `deploy`, `terraform`.
   - **Obligatorio cubrir fuera:** Flexbox/CSS Grid/Responsive (MDN / Kevin Powell), Accesibilidad (web.dev / WCAG), TypeScript profundo, AppSec OWASP/OAuth2 defensivo y Observabilidad práctica (Grafana/Prometheus/OpenTelemetry).
2. **Si eliges JS/TS + React/Next + Node/Nest:**
   - **No sigas `/backend/javascript` tal como está.** Toma dentro de EDteam solo piezas puntuales (`html`, `git`, `postgresql`, `react`, `estado-react`, `next`, `playwright`, `docker`, y los **huérfanos** `nest`, `microservicios-nest`, `arquitectura-hexagonal`, `supabase`, `jwt`, `github-actions`, `deploy`, más `mcp`/`sdd`/`skills-rules` una vez tengas bases).
   - **Obligatorio cubrir fuera (imprescindible):** Flexbox/CSS Grid/Responsive + Accesibilidad (MDN / The Odin Project), JavaScript moderno (`async/await`, Event Loop, ES Modules — `javascript.info`), TypeScript + Zod, Vitest + React Testing Library, Prisma/Drizzle, MongoDB/Redis caché, Seguridad Web OWASP/OAuth2 y Observabilidad — idealmente apoyándote en **Full Stack Open** o **The Odin Project** (gratuitos) y construyendo **2–3 proyectos Full Stack propios desde cero** con tests, CI/CD y despliegue real.

---

## 8. Límites de esta Auditoría

- **Videos privados tras paywall y foros internos autenticados:** La auditoría verificó el 100% de metadatos públicos, temarios completos (módulos, descripciones, títulos y duraciones de lección) y repositorios públicos de GitHub, pero sin suscripción activa no se reprodujeron los streams privados ni se midió el tiempo de respuesta dentro de los hilos privados por clase en `app.ed.team` (es posible que algún instructor mencione brevemente de paso conceptos como `async/await` o `aria-label` sin que exista lección dedicada, lo cual no subsana la brecha curricular).
- **Compilación en vivo de repositorios 2020–2023:** Se auditaron manifiestos (`package.json`, `pom.xml`) y código fuente en `github.com/edteamlat`, sin ejecutar localmente builds antiguos de 2020–2022 contra runtimes 2026 (Node 22/24, Python 3.12+).
