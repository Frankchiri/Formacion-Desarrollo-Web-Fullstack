# Ruta Maestra Full Stack "Sin Concesiones" (100% Video en Español): Auditoría del Temario Oficial de KeepCoding y Cronograma de 32 Semanas (`4h/día`)

> [!IMPORTANT]
> **Tres decisiones ejecutivas tras auditar el PDF oficial de KeepCoding (edición julio 2026) y tu disponibilidad de `4h/día`:**
> 1. **Lexpin Online:** **Cancela antes de pagar el Mes 2.** Al pagar mes a mes no tienes costo hundido; conservas lo aprendido de Internet y consola Bash del Mes 1 y liberas 10 horas semanales de llamadas grupales lentas.
> 2. **KeepCoding (`760h · 9,5 meses`):** Incluso **ignorando por completo el precio** y evaluando **únicamente calidad y completitud técnica**, el PDF oficial de julio 2026 revela **recortes y vacíos críticos** (promete DevOps/Cloud en portada pero **no tiene ningún módulo de Docker ni Cloud**, eliminó su módulo de *Testing con JS* y el de *Frontend con JS/DOM*, usa *Parcel* y *SASS* sin *Tailwind CSS*, comprime *todo Next.js + Redux + Testing* en un solo módulo de 2 semanas de clase, y no cubre *NestJS*, *ORMs con PostgreSQL* ni *Playwright*). Con tus **4 h diarias**, esperar e inscribirte ahí te frenaría y te dejaría con menos profundidad técnica.
> 3. **Tu Stack Definitivo de Máxima Calidad (sin escatimar en herramientas):** Combinar **`DevTalles PRO`** (Fernando Herrera) + **`Codely Pro Standard`** (arquitectura, testing y buenas prácticas nivel Mid/Senior) + **`JSCamp` de Midudev** + **2 cursos puntuales de Soy Dalto** (*HTML/CSS 2024* y *Docker nov. 2026*), sumando opcionalmente **revisiones de código 1 a 1 en vivo** sobre tus proyectos hito. Con `20–24 h/semana`, completarás en **32 semanas (~7,5 meses)** una formación notablemente más profunda y completa que KeepCoding, Lexpin y EDteam juntos.

---

## 1. Auditoría Forense del PDF Oficial de KeepCoding (*Actualizado a julio de 2026*)

Gracias al folleto oficial de 19 páginas que compartiste, pudimos contrastar las promesas comerciales (pp. 1–6) contra los **13 módulos reales del plan de estudios (pp. 7–14 y p. 18)**:

### 1.1 Lo que KeepCoding SÍ hace muy bien (y que hemos incorporado a tu ruta)
1. **Acompañamiento humano y simulación Scrum (pp. 6 y 15–17):** Profesores en activo, práctica en equipo con Scrum para el MVP final y red de empleabilidad (especialmente útil para quien reside en España).
2. **Módulo 8 — *Backend avanzado con Node.js* (p. 12):** Incluye dos temas reales de producción muy valiosos: **colas de tareas pesadas en segundo plano** (procesamiento de imágenes y envío de correos), **internacionalización (i18n)** y documentación con **OpenAPI / Swagger**.
3. **Módulo 10 — *Adversarial Programming* (p. 13):** Un enfoque de ingeniería de 2026 muy acertado: diseñar **barreras deterministas, modelos de amenazas y contención alrededor de agentes LLM** (*"No le pidas a la IA que tenga cuidado; monta las cosas para que ser descuidada no importe"*).

### 1.2 Las 6 Falencias Técnicas Verificadas en el Propio PDF de KeepCoding

| # | Evidencia exacta en el PDF de KeepCoding (julio 2026) | Impacto real en tu formación Full Stack | Cómo lo supera tu Ruta "Sin Concesiones" |
|---:|---|---|---|
| **1** | **Promesa incumplida en DevOps y Cloud:** La portada (p. 1) promete *"desplegar tus aplicaciones en el cloud con DevOps y Cloud Computing"*, pero en los **13 módulos (pp. 7–13) hay `0` módulos de Docker, `0` de AWS/Cloud y `0` de Linux VPS/HTTPS**. *Integración Continua con GitLab* aparece solo como una charla suelta en *Extra: Master Classes* (p. 14). | Saldrías sin saber contenerizar apps multicapa (`Node + Postgres`), asegurar un servidor Linux con HTTPS ni montar pipelines completos de CI/CD en GitHub Actions. | **3 cursos dedicados en video:** *Docker desde CERO nov. 2026* (Dalto/Estudio 219 con VPS + Caddy HTTPS) + *Docker Guía Práctica* (DevTalles, `134 lecc.`) + *CI con GitHub Actions* (Codely + JSCamp). |
| **2** | **Módulos recortados que olvidaron borrar del cuadro docente (p. 5 vs. pp. 7–13):** En la p. 5 figuran profesores para *"Desarrollo Frontend con JavaScript"*, *"FrontEnd Pro"* y *"Testing con JavaScript"*, pero **esos 3 módulos fueron eliminados del temario (pp. 7–13)**. | **1)** Salto sin módulo de **DOM, eventos del navegador y Fetch en JS nativo** entre Módulo 2 (sintaxis JS, p. 9) y Módulo 7 (React, p. 11).<br>**2)** **Testing queda mutilado:** pasa de tener módulo propio a ser un único bullet al final del Módulo 9 (p. 12), sin Playwright E2E ni testing de APIs en Node. | *JS Moderno* (DevTalles, `229 lecc.`) + *JSCamp Mód. 03* (DOM/Fetch/XSS) + **bloque completo de Testing** (*Testing en Frontend* y *TDD* en Codely + *NestJS Testing E2E* `123 lecc.` en DevTalles + *Playwright* en JSCamp). |
| **3** | **Compresión extrema en Módulo 9 (*React Avanzado*, p. 12):** Según p. 6, cada módulo dura **3 semanas (2 de clase en directo + 1 de práctica)**. En esas 2 semanas de clase meten: patrones de React, `<Suspense />`, formularios, **Redux**, **todo Next.js** y **Testing**. | Ver **Next.js** como un subtema dentro de 2 semanas de clases es apenas una introducción superficial (~4–6 h), insuficiente para dominar App Router, RSC, Server Actions, caché y SSR/ISR. | Curso completo dedicado de **423 lecciones** (*Next.js: El framework de React para producción* en DevTalles) + **452 lecciones** de *React con TypeScript*. |
| **4** | **Herramientas desfasadas en Módulo 6 (*TypeScript*, p. 11) y estado en React:** La p. 11 arrastra un error de copia/pega en su objetivo (repite el texto de Node/MongoDB del Mód. 5) y junta en 2 semanas **TypeScript + `SASS/SCSS` + `Parcel`**. **0 menciones a `Tailwind CSS` y `Vite`**; prioriza **Redux** sobre **TanStack Query / Zustand**. | *Parcel* casi no se usa en la industria actual frente a *Vite*; no saber *Tailwind CSS*, *Shadcn/ui* ni *TanStack Query* te deja desalineado con las ofertas modernas de React/Next.js. | **Vite** desde el día 1 en JS + *TailwindCSS* (DevTalles + Codely) + *Shadcn/ui* (`74 lecc.`) + *TanStack Query* (`83 lecc.`) + *Zustand* (`78 lecc.`) + *TypeScript Moderno y Avanzado* (DevTalles + Codely). |
| **5** | **Backend sin framework empresarial TypeScript ni ORM SQL:** Empieza con 2 módulos de **Python + Jupyter** (pp. 7–8), repite el temario del *Pre-bootcamp* en *Módulo 1: Web 101 ("Sin práctica", p. 8)* y hace todo el backend en JS con Express + `nodemon` + MongoDB (pp. 10 y 12). **0 `NestJS`, 0 `Prisma/TypeORM` con PostgreSQL, 0 `Redis`, 0 Arquitectura Hexagonal**. | En España y LATAM, el estándar corporativo sobre Node.js es **TypeScript + NestJS + PostgreSQL con ORM y migraciones**, además de arquitectura limpia/hexagonal. | *Node.js* (`391 lecc.`) + *NestJS* (`228 lecc.`, con Swagger/OpenAPI y Postgres) + *NestJS Microservicios y Colas* (`199 lecc.`) + **Arquitectura Hexagonal y DDD en TypeScript** (Codely). |
| **6** | **Ritmo lento con casi 2 meses muertos:** `9,5 meses` incluyen **7 semanas de vacaciones** (1 sem. Semana Santa, todo agosto y 2 sem. Navidad, p. 18) pensadas para ~12 h/sem. | Teniendo **4 horas diarias (20–24 h/sem)**, un grupo síncrono avanza a la mitad de tu capacidad real. | Avance continuo y sin tiempos muertos: **32 semanas (~7,5 meses)** de inmersión pura de ingeniería. |

---

## 2. Arquitectura de tu Stack "Sin Concesiones" (100% Video en Español)

Al priorizar **máxima calidad y completitud antes que costo**, integramos las **4 mejores fuentes en video en español**, asignando cada área exclusivamente a su referente número uno:

1. **DevTalles PRO (`cursos.devtalles.com` — \$198 USD/año):** Tu **columna vertebral práctica de construcción** (Git, JS Moderno, TS Moderno, Tailwind, React en TS, TanStack Query, Zustand, Shadcn/ui, Next.js, PostgreSQL, Node.js, NestJS, Microservicios/Colas, NestJS Testing, SOLID, Clean Architecture y Agentes/Spec-Driven Development). *Incluye acceso a `+DevTalles` si deseas sesiones en vivo con Fernando Herrera.*
2. **Codely Pro Standard (`codely.com` — 299 €/año, o mensual 19 €–29 € en los meses intermedios/finales):** Tu **capa de ingeniería Senior** en video en español, donde ningún bootcamp generalista llega: *TypeScript Avanzado (DX, `satisfies`, Utility Types)*, *Testing: Introducción y buenas prácticas*, *TDD*, *Testing en Frontend*, *Arquitectura Hexagonal (Frontend y Backend)*, *DDD en TypeScript* e *Integración Continua con GitHub Actions*.
3. **Midudev — `JSCamp` (`jscamp.dev` — Gratis, 305+ clases en video) + clases de Auth en Node:** Tu **laboratorio transversal Full Stack** para reforzar DOM/XSS, validación con `Zod`, seguridad defensiva (`bcrypt`, Cookies `HttpOnly`, JWT, Anti-SQLi, CORS) y **Testing E2E con Playwright**.
4. **Soy Dalto (`@soydalto` — Gratis, selección estricta de 2 videos):** Únicamente terminar su excelente **HTML y CSS (2024)** desde la hora 6 en que vas, y al final su **Curso de Docker desde CERO (nov. 2026 con Estudio 219)** para despliegue real en VPS Linux con hardening y HTTPS en Caddy.

> [!TIP]
> **¿Cómo sumar el único ingrediente valioso de un bootcamp en vivo (revisión humana 1 a 1)?**
> En lugar de gastar ~3.500 €–7.000 € por clases grupales lentas, contrata **6 sesiones puntuales de mentoría/Code Review 1 a 1 en vivo en español** (2 sesiones al cerrar cada uno de tus 3 Proyectos Hito, por ejemplo con un Senior/Tech Lead hispanohablante en *MentorCruise* o en el itinerario mentorizado de *JSCamp*) para que auditen tus Pull Requests reales en GitHub y te hagan **simulacros de entrevista técnica en directo**.

---

## 3. Cronograma Maestro Intensivo de 32 Semanas (`4 horas/día` Lun–Vie = `20h/sem` + extra opcional fin de semana)

> **Distribución diaria recomendada de tus 4 horas:**
> - **Horas 1 y 2 (`120 min`):** Estudio activo del video en español con el editor abierto (pausando, escribiendo cada línea, tomando notas técnicas breves y entendiendo el *porqué*).
> - **Horas 3 y 4 (`120 min`):** Práctica deliberada sin mirar el video (resolver retos, romper y depurar el código, y avanzar tu proyecto propio con las técnicas del día).

```mermaid
flowchart LR
    B1["Semanas 1-3: HTML/CSS Pro, Tailwind y Git Completo"] --> B2["Semanas 4-8: JS Moderno (Vite/ESM) y TypeScript Avanzado"]
    B2 --> B3["Semanas 9-17: React TS, Estado, Testing UI, Hexagonal Front y Next.js"]
    B3 --> B4["Semanas 18-20: Modelado SQL y PostgreSQL en Docker"]
    B4 --> B5["Semanas 21-28: Node, Seguridad, NestJS, Colas/Microservicios, DDD y Testing API/E2E"]
    B5 --> B6["Semanas 29-32: Docker VPS HTTPS, GitHub Actions CI/CD, IA con Guardrails y Proyecto Estrella"]
```

### Bloque 1 (Semanas 1 a 3 · `~60–70 h`) — Maquetación Avanzada, Arquitectura CSS/Tailwind y Git Profesional
*Arrancas mañana mismo desde donde estás hoy (con Internet + Bash del Mes 1 ya cubiertos):*

- [ ] **Semana 1 y mitad de Semana 2:** Terminar **Soy Dalto — *Curso de HTML y CSS desde CERO*** (`ELSm-G201Ls`, desde la **hora `06:00:00` hasta `24:01:02`**, saltando `19:31–20:09` de hosting compartido y evitando `role="slider"` en carruseles). Completa sus 5 proyectos UI + *VS Code: Mejora tu velocidad para codificar* (`51 lecc.`, DevTalles).
- [ ] **Mitad de Semana 2:** **DevTalles — *TailwindCSS: Para desarrolladores de software*** (`51 lecc.`) + **Codely — *Buenas prácticas con CSS: Colores (`oklch` y accesibilidad visual)* y *Tailwind CSS: Arquitectura y buenas prácticas***.
- [ ] **Semana 3:** **DevTalles — *GIT+GitHub: Control de versiones desde Cero*** (`132 lecciones`, edición vigente: ramas, conflictos, `stash`, `rebase`, `cherry-pick`, `revert`, tags, SSH y Pull Requests).

---

### Bloque 2 (Semanas 4 a 8 · `~100–115 h`) — Dominio Profundo de JavaScript Moderno y TypeScript Avanzado
*Cero atajos: aquí construyes la base que el 80% de los juniors de bootcamp no tiene.*

- [ ] **Semanas 4 a 6:** **DevTalles — *JavaScript Moderno: Guía para dominar el lenguaje*** (`229 lecciones`: modo estricto, destructuración, inmutabilidad, prototipos/clases privadas, Vite, ES Modules `import`/`export`, Event Loop, Promesas, `async/await`, Fetch y CRUD HTTP) + en paralelo **Midudev — *JSCamp Módulo 03: JavaScript*** (`28 clases`: delegación de eventos, `Optional Chaining`, prevención de XSS en DOM y Web Components).
- [ ] **Semanas 7 y 8:** **DevTalles — *TypeScript: Tu completa guía y manual de mano*** (`/courses/typescript-moderno`, edición nueva de `45 lecciones` + 50 scripts; *no la Legacy*) + **Codely — *De JavaScript a TypeScript* y *TypeScript Avanzado: Mejora tu Developer eXperience*** (`strictNullChecks`, `unknown`/`never`, *Type Narrowing*, genéricos, *Utility Types* y `satisfies`).
- [ ] **Entregable Hito 1 (fin de Semana 8):** Aplicación web propia en **TypeScript estricto + Vite + Tailwind CSS** consumiendo una API real con manejo de errores, cancelación (`AbortController`) y estado persistente, desplegada públicamente. *(Opcional: Sesión 1 de Code Review 1 a 1 con un Senior).*

---

### Bloque 3 (Semanas 9 a 17 · `~180–200 h`) — Ingeniería Frontend Completa: React TS, Estado, Testing UI, Arquitectura y Next.js
*Supera de forma aplastante los Módulos 7 y 9 de KeepCoding.*

- [ ] **Semanas 9 a 12:** **DevTalles — *React: de cero a experto*** (**edición actual de `452 lecciones` 100% en TypeScript**: Hooks, custom hooks, patrones de composición, consumo de APIs y pruebas) + los 3 estándares modernos en DevTalles:
  - *TanStack Query - Gestor de estado asíncrono* (`83 lecc.`)
  - *Zustand: Gestor de estado para React* (`78 lecc.`)
  - *Shadcn/ui: Componentes accesibles y personalizables* (`74 lecc.`, componentes WAI-ARIA + iconos SVG).
- [ ] **Semana 13 (Calidad y Arquitectura Frontend Senior):** **Codely — *Testing: Introducción y buenas prácticas*, *Testing en Frontend* y *Arquitectura Hexagonal en Frontend*** (aprende a desacoplar lógica de UI y testear componentes y casos de uso sin tests frágiles).
- [ ] **Semanas 14 a 17:** **DevTalles — *Next.js: El framework de React para producción*** (`423 lecciones` completas: App Router, Server Components vs. Client Components, Server Actions, SSR/ISR, caché, SEO, autenticación, pasarela de pagos/e-commerce y despliegue).
- [ ] **Entregable Hito 2 (fin de Semana 17):** Aplicación Frontend/SSR propia en **Next.js + TypeScript + Tailwind/Shadcn + TanStack Query** con suite de tests de componentes y dominio desacoplado. *(Opcional: Sesión 2 de Code Review 1 a 1).*

---

### Bloque 4 (Semanas 18 a 20 · `~60–70 h`) — Modelado de Datos y PostgreSQL de Producción

- [ ] **Semanas 18 a 20:** **DevTalles — *SQL de cero: Tu guía práctica con PostgreSQL*** (`184 lecciones` sobre PostgreSQL real en contenedor: modelo Entidad-Relación, normalización, DDL/DML, `JOIN`s complejos, subconsultas, constraints, transacciones, vistas, funciones, *triggers*, índices y optimización de consultas).

---

### Bloque 5 (Semanas 21 a 28 · `~160–190 h`) — Backend Empresarial, Seguridad Web, NestJS, Colas/Microservicios, DDD y Testing E2E
*Cubre todo Node + NestJS + Seguridad OWASP + Colas/Swagger (lo mejor del Mód. 8 de KeepCoding) + Arquitectura Hexagonal/DDD.*

- [ ] **Semanas 21 a 23 (Node.js, Clean Architecture y Seguridad Defensiva):**
  - **DevTalles — *Node.Js: De cero a experto*** (edición vigente de `391 lecciones`: arquitectura limpia, REST, ORM **Prisma** con PostgreSQL y MongoDB, WebSockets, subida de archivos, webhooks y testing) + *Node - Autenticación Rest con Clean Architecture* (`44 lecc.`).
  - **Midudev — *Seguridad y Validación en Node.js*** (*JSCamp Mód. 06 y 07* + clases de Auth en YouTube: validación estricta en frontera con **`Zod`**, hashing de contraseñas, **Cookies `HttpOnly` + `SameSite`**, rotación de JWT, **CORS** estricto y prevención de SQL Injection/XSS).
- [ ] **Semanas 24 y 25 (Estándar Corporativo NestJS + Swagger + RBAC):**
  - **DevTalles — *Nest: Desarrollo backend escalable con Node*** (`228 lecciones`: inyección de dependencias, TypeORM/Prisma + PostgreSQL, DTOs, autenticación JWT y autorización por roles, documentación **OpenAPI / Swagger** y despliegue).
- [ ] **Semana 26 (Testing Backend, TDD y Playwright E2E):**
  - **DevTalles — *NestJS + Testing: Pruebas unitarias y end to end (e2e)*** (`123 lecc.`) + **Codely — *Curso de TDD*** + **Midudev — *JSCamp Mód. 07: Testing E2E con Playwright***.
- [ ] **Semanas 27 y 28 (Colas/Eventos, Microservicios, SOLID y DDD/Hexagonal):**
  - **DevTalles — *Principios SOLID y Clean Code*** (`70 lecc.`) + selección práctica de ***NestJS + Microservicios: Aplicaciones escalables y modulares*** (`199 lecc.`: mensajería asíncrona, colas/eventos y comunicación entre servicios — cubre y amplía las colas de tareas del Módulo 8 de KeepCoding).
  - **Codely — *Arquitectura Hexagonal* y *Domain-Driven Design (DDD) en TypeScript***.

---

### Bloque 6 (Semanas 29 a 32 · `~80–95 h`) — DevOps Real (Docker + VPS Cloud + CI/CD), Ingeniería con IA ("Adversarial Guardrails") y Proyecto Final

- [ ] **Semana 29 (Docker, Hardening Linux y Despliegue HTTPS):**
  - **Soy Dalto / Estudio 219 — *Curso de DOCKER desde CERO*** (`aYwcDTJdczQ`, nov. 2026, `2h 55m`, material de `estudio219.com/?curso=docker`: Node + Postgres 17, `healthcheck`s, tests en contenedor, despliegue en VPS Linux en la nube con `cap_drop`/`read_only` y HTTPS automático con **Caddy 2**) + refuerzo en **DevTalles — *Docker: Guía práctica de uso para desarrolladores*** (`134 lecc.`).
- [ ] **Semana 30 (CI/CD Profesional + "Adversarial Programming" / Guardrails para IA):**
  - **CI/CD:** **Codely — *Integración Continua con GitHub Actions*** + **Midudev — *JSCamp Mód. 12: GitHub Actions*** (`18 clases`: workflows automatizados de lint, build, tests con contenedores y despliegue continuo).
  - **Ingeniería con Agentes de IA y Barreras Deterministas (equivalente práctico y superior al Módulo 10 de KeepCoding):** **DevTalles — *Arquitectura Limpia: Desarrollo de Software en la era del IA*** (`97 lecc.`) + ***Codex / Claude Code: agentes, skills, MCP y Spec-Driven Development*** (`151 lecc.`: cómo imponer especificaciones, tipos estrictos, tests y *guardrails* deterministas a los agentes de código) + **JSCamp Mód. 09** (integrar LLMs con streaming y *rate-limiting* en tu propio backend).
- [ ] **Semanas 31 y 32 (Proyecto Estrella Full Stack de Graduación):**
  - Construcción 100% propia (sin seguir ningún tutorial) de un **SaaS / Plataforma Full Stack en producción**: **Next.js (App Router + TS + Tailwind/Shadcn + TanStack Query)** + **NestJS (Arquitectura Limpia/Hexagonal + PostgreSQL + Prisma/TypeORM + Swagger + Auth Cookies `HttpOnly`/RBAC + cola asíncrona)** + **Tests unitarios, integración y Playwright E2E ejecutándose en cada Pull Request con GitHub Actions** + **Despliegue Dockerizado en VPS Cloud con HTTPS y monitoreo de errores**. *(Cierra con una revisión de código y simulacro de entrevista técnica 1 a 1).*

---

## 4. Resumen de Suscripciones a Activar (Solo lo Necesario y en el Momento Exacto)

1. **Hoy mismo (\$0 USD):** Cancela la renovación del Mes 2 de Lexpin, abre tu cuenta gratuita en **`jscamp.dev`** y continúa mañana desde la **hora 6 de HTML y CSS de Soy Dalto**.
2. **En la Semana 2 (`DevTalles PRO` — \$198 USD/año o \$18 USD/mes):** Actívalo al iniciar *TailwindCSS* y *GIT+GitHub* (recuerda ignorar siempre cualquier curso con prefijo `Legacy -`).
3. **A partir de la Semana 7 (`Codely Pro Standard` — 299 €/año o plan mensual):** Actívalo cuando entres a *TypeScript Avanzado*, *Testing Frontend*, *Arquitectura Hexagonal/DDD* y *GitHub Actions*.
