# PROJECT.md — Carta del Proyecto, Justificación de Decisiones e Hitos de Empleabilidad y Agencia AI-First

---

## 1. Visión y Objetivo Final

Transformar la dedicación constante de **`3 horas diarias` de lunes a viernes (`7:00 pm – 10:00 pm` = tope `15,0 h/semana` de visualización activa en video y ejercicios simultáneos en vivo)** más **`+6 a 10 h/semana` adicionales y aparte para proyectos de software**, durante **66 semanas (~15,2 meses)**, en un perfil integral de **Desarrollador(a) Web Full Stack + Python AI/Data Engineer**, capaz de diseñar, testear, asegurar, observar y desplegar en producción plataformas SaaS B2B y motores propios de análisis de datos y pipelines agénticos para una **AI First Business Growth Agency** (además de superar entrevistas técnicas exigentes), estudiando **100% mediante formación en video en español**.

---

## 2. Punto de Partida y Decisiones Estratégicas de la Sesión (21/12/2026)

Antes de consolidar la ruta maestra (hoy unificada en [`./STATE.md`](./STATE.md); respaldo original inmutable en [`./artefactos/05_ruta_maestra_fullstack_final.md`](./artefactos/05_ruta_maestra_fullstack_final.md)), se auditaron con evidencia primaria cuatro alternativas reales:

1. **EDteam (`https://ed.team`) — *Descartada como suscripción principal*:**
   - Se auditaron sus 324 cursos, 14 escuelas y 43 rutas ([`./artefactos/01_analisis_edteam_fullstack.md`](./artefactos/01_analisis_edteam_fullstack.md)).
   - *Motivo técnico:* No tiene ruta Full Stack; su curso `CSS (2024)` eliminó Flexbox, Grid y Responsive; en las rutas de JS/React/Node el `63,7%` de las horas provienen de 2019–2022 (`javascript` 2020 sin `async/await` ni ES Modules, `typescript` 2022 con nota 3.98/5); sus mejores cursos de NestJS/arquitectura están huérfanos fuera de rutas; y carece de Prisma/Drizzle, Vitest/Testing Library, Redis caché, accesibilidad y seguridad web defensiva.

2. **Playlist de Desarrollo Web de Soy Dalto (`82h 47m 54s`, 11 videos) — *Selección quirúrgica de solo 2 cursos*:**
   - Se auditaron los 11 videos al segundo, sus transcripciones habladas, sus repositorios en GitHub y su curso externo de Docker de noviembre 2026 ([`./artefactos/02_analisis_soydalto_fullstack.md`](./artefactos/02_analisis_soydalto_fullstack.md)).
   - *Qué se rescata:* **1)** *Curso de HTML y CSS desde CERO (marzo 2024, 24 h)* — muy superior al CSS de EDteam y al Mes 1 de Lexpin (corrigiendo puntualmente su mal uso de `role="slider"` ARIA y la ausencia de `<svg>`); y **2)** fuera de la playlist, su excelente *Curso de DOCKER desde CERO (nov. 2026, `2h 55m`, producido junto a Estudio 219)* con Node 24 ESM + PostgreSQL 17 + hardening en VPS Linux + Caddy HTTPS.
   - *Qué se descarta:* Toda su trilogía de *JavaScript (2020–2021, `27h 21m`)* por haber quedado truncada sin ES Modules (`import`/`export`), con la clase de destructuración cortada en edición, error conceptual entre `var` y globales implícitas (que rompen en `'use strict'`) y errores de `SyntaxError` y corrupción de referencias en su repositorio oficial, además de sus videos de Python básico, Hosting compartido y Wix Studio.

3. **Bootcamp Lexpin Online (*Fullstack + IA*, 9 meses, pago mensual) — *Cancelación tras el Mes 1*:**
   - El usuario completó y pagó únicamente el **Mes 1** (donde adquirió fundamentos útiles de Internet/HTTP y consola Bash), detectando que el bloque de HTML y CSS era mucho más superficial que las primeras 6 horas del curso de HTML/CSS de Soy Dalto.
   - La auditoría de su malla confirmó dilución por clases grupales en Google Meet y dispersión severa en los Módulos 2 y 3 (introduce *WordPress* en medio de TS/React e *Introducción a Python* en medio de Next.js/Node). Al ser pago mensual, se decidió cortar antes del Mes 2 sin pérdida financiera.

4. **KeepCoding (*Desarrollo Web Full Stack Bootcamp*, PDF oficial actualizado a julio 2026, `760 h`, `9,5 meses`) — *Descartado tras auditoría forense*:**
   - Se auditó página por página su folleto oficial de 19 páginas ([`./artefactos/04_auditoria_keepcoding_fullstack.md`](./artefactos/04_auditoria_keepcoding_fullstack.md)) priorizando **calidad y completitud antes que precio**.
   - *Motivo técnico:* Aunque destacan sus prácticas de colas/Swagger (Mód. 8) y *Adversarial Programming* para agentes de IA (Mód. 10), el propio PDF evidenció que no tiene **ningún módulo de Docker ni Cloud** pese a prometerlo en portada, eliminó sus módulos dedicados de *Testing con JS* y *Frontend JS/DOM*, agrupa TypeScript con *Parcel* y *SASS* sin enseñar *Tailwind CSS* ni *Vite*, comprime *todo Next.js + Redux + Testing* en 2 semanas de clase, no enseña *NestJS* ni ORMs tipados con PostgreSQL, y frena el ritmo del usuario con inscripciones cerradas y casi 2 meses de vacaciones. Sus 3 fortalezas reales se incorporaron y ampliaron dentro del plan maestro.

5. **Refuerzo Estructural en Lógica de Programación y Algoritmia (27/12/2026) — *Ampliación de 32 a 34 semanas*:**
   - Al partir de **cero absoluto en lógica de programación**, se auditaron alternativas en español para evitar saltar de HTML/CSS directo al DOM sin pensamiento algorítmico previo.
   - Se descartaron cursos con desvío a Python (como *Lógica de Programación* de MoureDev `TdITcVD64zI`) y series con antipatrones de funciones impuras (`console.info` en ternarios anidados sin `return` ni ES Modules en JonMircha `#34–#43`).
   - Se integró un bloque completo de 3 piezas en el Bloque 2 (+2 semanas exclusivas): **1)** trilogía CS de **Commit Academy — BettaTech** (*Lógica Booleana y Diseño de Algoritmos*, *Estructuras de Datos* y *Análisis de Algoritmos / `Big O`*), **2)** *Programación para principiantes (`Progra-101`, Secc. 1–6)* de **DevTalles** en Node.js + TS/JS (posponiendo su Secc. 7 de React al Bloque 3), y **3)** las `12 suites (~120 katas)` con funciones puras en Node ES6+ de `mouredev/hello-javascript`.

6. **Integración de Ingeniería de Datos y Pipelines Agénticos en Python + Reestructuración Horaria Realista (02/01/2027) — *Ampliación calibrada de 34 a 66 semanas*:**
   - *Nuevo régimen horario sostenible:* Se reestructuró el estudio nocturno a **`3 h/día` de lunes a viernes (`7:00 pm – 10:00 pm` = tope `15,0 h/semana`, media calibrada `14,03 h/semana` con cero bloques desbordados)** dedicadas exclusivamente a visualización activa en español y resolución simultánea de ejercicios en vivo, separando las entregas de `./practicas/` y los Proyectos Hito como **horas adicionales y aparte (`+6 a 10 h/semana`)**.
   - *Suscripción mensual de Codely Pro desde Semana 4:* Se confirmó activar **Codely Pro en modalidad mensual desde la Semana 4** para cursar cada bloque arquitectónico (`Tailwind/CSS oklch`, `ESLint`, `TS Avanzado`, `Testing/Hexagonal`, `TDD/DDD/Infraestructura`, `IA: Embeddings y RAG`, `CI/CD` y `Observabilidad`) en su orden cronológico natural sin diferir asignaturas.
   - *Nuevo Bloque 6 (Semanas 46–59) para una AI First Business Growth Agency:* Tras consolidar la base completa Full Stack TypeScript (`S1–S45`), se incorporó una etapa 100% VOD en español de **Python 3.12+ con `uv` (prohibiendo `Anaconda`)**, testing con **`Pytest`** (Udemy), ciencia e ingeniería de datos B2B con **`Pandas`/`NumPy`/`Scikit-Learn`** y **`Polars 1.x` + `Parquet`** (Udemy), microservicios asíncronos con **`FastAPI` + `Pydantic v2` + `SQLAlchemy`/`Alembic` + `PostgreSQL`** (DevTalles), fundamentos de SDKs/costos de IA (DevTalles) y orquestación agéntica de producción (**`PostgreSQL + pgvector`** multi-tenant en Codely/DevTalles, **`LangGraph`** y **`MCP` con seguridad Auth** en Techmind Academy, **`CrewAI Flows`** en Udemy y **`n8n + MCP`** en DevTalles restringido a conectores periféricos), sumando un **Hito 3 en Python** (`S59`) y elevando la graduación a un **Hito 4 SaaS Políglota** (`S66`).

---

## 3. Especificación de los 4 Proyectos Hito de Portafolio

Para garantizar capacidad real de producción empresarial y evitar el *"Tutorial Hell"*, la ruta exige construir **4 proyectos originales** en horas dedicadas aparte (en repositorios independientes bajo `C:\Users\Madelein\Proyectos\`, nunca copias de los proyectos de clase):

### Hito 1 — Semana 16 (`..\hito-1-ts-web-app`): Aplicación Web Interactiva en TypeScript Puro
- **Stack:** HTML5 semántico, Tailwind CSS + temas accesibles (`oklch`), TypeScript estricto (`strict: true`), Vite, ESLint, Fetch API + `AbortController`.
- **Competencias evaluadas:** Manipulación limpia del DOM sin frameworks, arquitectura modular (`import`/`export`), elección adecuada de estructuras de datos (`Map`/`Set`) y complejidad `Big O`, manejo de asincronía, estados de carga/error/vacío, prevención de XSS al renderizar datos dinámicos, diseño *responsive* accesible y despliegue estático público.

### Hito 2 — Semana 29 (`..\hito-2-nextjs-frontend-pro`): Aplicación Frontend / SSR Moderna con Dominio Desacoplado y Tests UI
- **Stack:** Next.js (App Router) + React + TypeScript + Tailwind CSS + Shadcn/ui + TanStack Query + Zustand + Suite de Testing Frontend.
- **Competencias evaluadas:** Separación entre Server Components y Client Components, formularios validados, caché y sincronización de estado asíncrono, aplicación práctica de **Arquitectura Hexagonal en Frontend** (casos de uso desacoplados de React), optimización Web Performance (Core Web Vitals) y pruebas automatizadas de componentes y lógica de UI en GitHub Actions.

### Hito 3 — Semana 59 (`..\hito-3-python-ai-data-engine`): Motor Python AI & Data B2B (Ingeniería de Datos, Scoring y Pipelines Agénticos)
- **Stack:** Python `3.12+` gestionado con `uv` (`ruff`, `Type Hints` estrictos), `FastAPI` + `Pydantic v2`, `SQLAlchemy`/`SQLModel` + migraciones `Alembic`, `PostgreSQL + pgvector`, `Polars 1.x` (`LazyFrame`/`Parquet`), `Scikit-Learn`, `LangGraph`, servidor `MCP` autenticado y `Pytest` en GitHub Actions.
- **Competencias evaluadas:** Ingesta y cruce tabular eficiente de datos comerciales multi-fuente (CRM/ERP/Ads) sin saturar RAM mediante `Polars`, modelo reproducible de *Lead Scoring* / segmentación RFM o *Churn* a costo `$0` por inferencia, RAG empresarial aislado por `tenant_id` sobre `PostgreSQL + pgvector` (cero `ChromaDB` local), flujos agénticos cíclicos con estado persistente, *Human-in-the-Loop*, `recursion_limit` y control presupuestario de tokens en `LangGraph`, exposición segura de herramientas vía `MCP` con Auth, e integración opcional de conectores periféricos con webhooks firmados (`n8n`).

### Hito 4 — Semana 66 (`..\hito-4-saas-ai-growth-agency` · Proyecto Estrella de Graduación): Plataforma SaaS Políglota *AI First Business Growth Agency* en Producción
- **Stack Completo Políglota:**
  - *Frontend:* Next.js (App Router, TypeScript, Tailwind, Shadcn/ui, TanStack Query, Zustand, portales cliente B2B y dashboards con streaming SSE).
  - *Backend Transaccional (TypeScript):* NestJS con Arquitectura Limpia/Hexagonal y principios DDD, PostgreSQL + Prisma/TypeORM con migraciones, Redis (caché y *rate-limiting*), mensajería asíncrona con **RabbitMQ** (puente desacoplado hacia los workers Python) y documentación OpenAPI/Swagger.
  - *Motor Analítico y Agéntico (Python):* Servicios y workers en `FastAPI` + `Polars` + `LangGraph` + `MCP` + `pgvector` ejecutando pipelines analíticos y agentes especializados con guardrails deterministas y auditoría de costos/latencia por cliente (*tenant*).
  - *Seguridad:* Validación estricta en todas las fronteras (DTOs/`Zod` en TS y `Pydantic v2` en Python), hashing robusto de contraseñas, autenticación mediante Cookies `HttpOnly` + `Secure` + `SameSite`, control de acceso basado en roles (RBAC) y aislamiento multi-tenant, seguridad MCP y `CORS`/headers endurecidos.
  - *Calidad, DevOps y Observabilidad:* Pirámide completa de tests políglota (`ESLint` + `Vitest` + integración + **Playwright E2E** en TS, y `ruff` + **`Pytest`** en Python) más Dependabot (`pnpm-lock.yaml` y `uv.lock`) ejecutándose como barrera obligatoria en **GitHub Actions (CI/CD)**; despliegue multicontenedor (*multi-stage builds* Node + Python/`uv`) con **Docker Compose** en un VPS Linux endurecido (`read_only`, `cap_drop`, redes internas), proxy inverso **Caddy 2** con HTTPS automático y observabilidad centralizada con **Loki, Grafana y Prometheus**.

> **Validación humana 1:1 (Asesor Senior):** Al cerrar cada uno de los **4 Proyectos Hito (Semanas 16, 29, 59 y 66)**, agenda **1 o 2 sesiones en vivo** con un Senior/Tech Lead hispanohablante exclusivamente para auditar tus Pull Requests en GitHub y realizar defensas arquitectónicas y simulacros técnicos (opciones y enlaces en la Sección 2 de [`./STATE.md`](./STATE.md)).
