# PROJECT.md — Carta del Proyecto, Justificación de Decisiones e Hitos de Empleabilidad

---

## 1. Visión y Objetivo Final

Transformar la dedicación constante de **`4 horas diarias` (`20–24 h/semana`)** durante **34 semanas (~8 meses)** en un perfil de **Desarrollador(a) Web Full Stack con bases reales de Ingeniería de Software**, capaz de superar entrevistas técnicas exigentes y construir, testear, asegurar y desplegar en producción aplicaciones web completas de principio a fin, estudiando **100% mediante formación en video en español**.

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

---

## 3. Especificación de los 3 Proyectos Hito de Portafolio

Para garantizar empleabilidad real y evitar el *"Tutorial Hell"*, la ruta exige construir **3 proyectos originales** (en repositorios propios bajo `C:\Users\Madelein\Proyectos\`, nunca copias de los proyectos de clase):

### Hito 1 — Semana 10: Aplicación Web Interactiva en TypeScript Puro
- **Stack:** HTML5 semántico, Tailwind CSS, TypeScript estricto (`strict: true`), Vite, ESLint, Fetch API + `AbortController`.
- **Competencias evaluadas:** Manipulación limpia del DOM sin frameworks, arquitectura modular (`import`/`export`), manejo de asincronía, estados de carga/error/vacío, prevención de XSS al renderizar datos dinámicos, diseño *responsive* accesible y despliegue estático público.

### Hito 2 — Semana 19: Aplicación Frontend / SSR Moderna con Dominio Desacoplado y Tests UI
- **Stack:** Next.js (App Router) + React + TypeScript + Tailwind CSS + Shadcn/ui + TanStack Query + Zustand + Suite de Testing Frontend.
- **Competencias evaluadas:** Separación entre Server Components y Client Components, formularios validados, caché y sincronización de estado asíncrono, aplicación práctica de **Arquitectura Hexagonal en Frontend** (casos de uso desacoplados de React), optimización Web Performance y pruebas automatizadas de componentes y lógica de UI.

### Hito 3 — Semana 34 (Proyecto Estrella de Graduación): Plataforma SaaS Full Stack en Producción
- **Stack Completo:**
  - *Frontend:* Next.js (App Router, TypeScript, Tailwind, Shadcn/ui, TanStack Query, Zustand).
  - *Backend:* NestJS con Arquitectura Limpia/Hexagonal y principios DDD, PostgreSQL + Prisma/TypeORM con migraciones, Redis (caché y *rate-limiting*), procesamiento asíncrono con colas de tareas y documentación OpenAPI/Swagger.
  - *Seguridad:* Validación estricta en frontera (DTOs/`Zod`), hashing de contraseñas, autenticación mediante Cookies `HttpOnly` + `Secure` + `SameSite`, control de acceso basado en roles (RBAC) y `CORS`/headers endurecidos.
  - *Calidad, DevOps y Observabilidad:* Pirámide completa de tests (unitarios, integración de API y **Playwright E2E**) ejecutándose como barrera obligatoria en **GitHub Actions (CI/CD)**; despliegue multicontenedor con **Docker Compose** en un VPS Linux endurecido (`USER node`, `cap_drop`, loopback interno), proxy inverso **Caddy 2** con HTTPS automático y monitoreo de logs/métricas.

> **Validación humana 1:1 (Asesor Senior):** Al cerrar cada uno de los **3 Proyectos Hito (Semanas 10, 19 y 34)**, agenda **1 o 2 sesiones en vivo** con un Senior/Tech Lead Full Stack hispanohablante exclusivamente para auditar tus Pull Requests en GitHub y realizar simulacros de entrevista técnica (opciones y enlaces en la Sección 2 de [`./STATE.md`](./STATE.md)).
