# GEMINI.md — Contexto General e Índice de Carga Bajo Demanda

> **Propósito de este archivo:** Punto de entrada ligero (*Nivel 0*) para agentes de IA. Contiene el perfil estable del proyecto y un **índice de rutas bajo demanda** para economizar ventana de contexto.
> - **Para el estado vivo actual** (semana, curso en curso, minuto/lección exacta y puntos débiles), carga siempre [`./STATE.md`](./STATE.md).
> - **Para prácticas activas y rúbricas**, carga [`./TASK.md`](./TASK.md).
> - **NO cargues los archivos de `./artefactos/` salvo que el usuario pregunte explícitamente por las auditorías históricas.**

---

## 1. Resumen Ejecutivo del Proyecto y Perfil del Usuario

- **Objetivo central:** Formarse como **Desarrollador(a) Web Full Stack + Python AI/Data Engineer de alto nivel técnico** orientado(a) a construir plataformas SaaS y motores propios de una **AI First Business Growth Agency** (Lógica de Programación, Estructuras de Datos y Complejidad `Big O`, ecosistema TypeScript, React, Next.js, PostgreSQL, Node.js, NestJS, Python 3.12+, `Pytest`, `Pandas`/`Polars`/`Scikit-Learn`, `FastAPI`, Pipelines Agénticos `RAG/pgvector`/`LangGraph`/`CrewAI`/`MCP`/`n8n`, Testing automatizado, Arquitectura Hexagonal/DDD, Docker, CI/CD y Observabilidad) en **66 semanas (~15,2 meses)**.
- **Preferencias innegociables del usuario:**
  1. **100% formación en video y en español** (pregrabado o en vivo). **Cero cursos basados en lectura.**
  2. **Prioridad absoluta en calidad, profundidad y completitud técnica** por encima del costo.
  3. **Disponibilidad real:** **`3 horas diarias` de lunes a viernes (`7:00 pm – 10:00 pm` = tope `15,0 h/semana`)** dedicadas **exclusivamente a visualización activa de videos en español + escritura manual simultánea y ejercicios de clase en vivo**, dejando **`+6 a 10 h/semana` adicionales y aparte** para desarrollar las prácticas de `./practicas/` y los **4 Proyectos Hito** de software.
- **Decisiones estratégicas cerradas (21/12/2026 – 02/01/2027):**
  - Cancelar **Lexpin Online** antes del Mes 2 (aprovechando Internet/HTTP y Bash del Mes 1), descartar **EDteam** como suscripción principal y descartar **KeepCoding** tras auditar su PDF oficial de julio 2026.
  - Activar **Codely Pro** en modalidad **mensual desde la Semana 4** para cursar cada bloque arquitectónico en su orden y tiempo natural, e integrar el **Bloque 6 de Python 3.12+, Análisis de Datos y Pipelines Agénticos** (`S46–S59`) con un ritmo nocturno calibrado sin desbordar `15,0 h/semana`.
- **Stack formativo acordado ("Sin Concesiones"):**
  - **Soy Dalto (`@soydalto`, Gratis):** *Solo* HTML/CSS 2024 y *Docker desde CERO* (nov. 2026 con Estudio 219). *(Trilogía JS 2020–2021 y curso Python 2023 descartados).*
  - **JSCamp — Midudev (`jscamp.dev`, Gratis):** Práctica transversal Full Stack, DOM/XSS, `Zod`, seguridad defensiva en Node, **Playwright E2E**, CI/CD e IA.
  - **DevTalles PRO — Fernando Herrera (`cursos.devtalles.com`):** Columna vertebral práctica Full Stack TS **y Python/IA** (Lógica desde cero `Progra-101`, Git, JS Moderno, TS Moderno, Tailwind, React TS, TanStack Query, Zustand, Shadcn/ui, Next.js, PostgreSQL, Node.js, NestJS, Microservicios, Testing, **Python**, **FastAPI**, **Python IA Aplicada**, **n8n + MCP**, **Patrones de Diseño Agéntico**, Docker y Clean Architecture — *excluyendo cursos `Legacy -`*).
  - **Codely Pro (`codely.com`, pago mensual desde Semana 4):** Capa de ingeniería Mid/Senior (Arquitectura CSS/Tailwind, ESLint, TS Avanzado, Testing Frontend, TDD, Arquitectura Hexagonal, DDD en TypeScript, Caché/Transacciones/RabbitMQ, **IA: Embeddings y RAG**, GitHub Actions, Observabilidad y Agent Harnesses).
  - **Commit Academy — BettaTech (`commitacademy.io`):** Base formal de Ciencias de la Computación en video (Lógica Booleana y diseño de algoritmos, Estructuras de Datos y Análisis de Algoritmos / Complejidad `Big O`).
  - **MoureDev (`hello-javascript` / `Hello-Python`, Gratis):** Gimnasio práctico de `~120` katas graduadas de lógica con funciones puras en Node.js ES6+ (`S7–S9`, sin mezclar Python antes de `S46`) y repositorio de apoyo `Hello-Python` en el Bloque 6 (`S46`).
  - **Udemy (Pack Datos, Testing y Multi-Agentes, compras puntuales vitalicias en oferta):** `Pytest`, `Python para Data Science (Pandas/NumPy/EDA/Scikit-Learn)`, `Polars 1.x` y `CrewAI Flows`.
  - **Techmind Academy — Santiago Hernández (`techmind.academy`, pago único vitalicio):** Especialización agéntica en Python con **`LangGraph`** (grafos cíclicos con estado) y servidores/clientes **`MCP`** con Python/`uv` y seguridad Auth.

---

## 2. Índice de Carga Bajo Demanda (Economía de Contexto)

Lee **únicamente** el fichero que corresponda a la tarea actual:

| Nivel | Ruta relativa | Qué contiene | Cuándo cargarlo en contexto |
|---:|---|---|---|
| **1** | [`./STATE.md`](./STATE.md) | **Única Fuente de Verdad (Ruta + Progreso):** cronograma de 66 semanas, URLs verificadas de plataformas y cursos (`1 curso = 1 fila`), minuto/lección exacta, suscripciones y radar de puntos débiles. | **Al iniciar cualquier sesión diaria** para consultar enlaces, saber dónde retomar o actualizar avance. |
| **1** | [`./TASK.md`](./TASK.md) | **Prácticas activas asignadas *just-in-time***, requisitos, rúbricas compartidas (IA + Asesor Senior) e historial de entregas aprobadas. | Al asignar, trabajar o revisar prácticas de curso. |
| **1** | [`./RULES.md`](./RULES.md) | Reglas innegociables pedagógicas, técnicas (`TypeScript strict`, `Python 3.12+`/`uv`/`Pytest`, testing, seguridad), anti-*tutorial hell* y cursos prohibidos (`Legacy` / `Anaconda`). | Antes de recomendar recursos, revisar código o diseñar ejercicios/proyectos. |
| **1** | [`./AGENTS.md`](./AGENTS.md) | Protocolo operativo del agente IA (Tutor Socrático, Tech Lead Pre-revisor de PRs y Gestor de `STATE.md`/`TASK.md`). | Al iniciar tutoría técnica, depuración, revisión de prácticas o actualización de estado. |
| **2** | [`./practicas/README.md`](./practicas/README.md) | Convención de carpetas de `./practicas/`, flujo Git por ramas/Pull Requests y plantilla de `REVIEW.md` (IA + Senior). | Al crear, entregar o evaluar una práctica en `./practicas/`. |
| **2** | [`./PROJECT.md`](./PROJECT.md) | Objetivos detallados, síntesis de decisiones sobre plataformas y especificaciones técnicas de los **4 Proyectos Hito**. | Al planificar los Proyectos Hito (Semanas 16, 29, 59 y 66) o revisar el porqué estratégico del plan. |
| **2** | [`./ARCHITECTURE.md`](./ARCHITECTURE.md) | Mapa completo del repositorio, separación `./practicas/` vs. repos de Hitos, niveles de carga y flujo Git. | Al modificar la estructura del repositorio o vincular nuevos proyectos. |
| **3** | [`./artefactos/01_analisis_edteam_fullstack.md`](./artefactos/01_analisis_edteam_fullstack.md) | Auditoría *verbatim* del catálogo completo de **EDteam** (324 cursos, 43 rutas, 89 huérfanos, precios y brechas). | **Solo** si el usuario pregunta detalles específicos sobre cursos o rutas de EDteam. |
| **3** | [`./artefactos/02_analisis_soydalto_fullstack.md`](./artefactos/02_analisis_soydalto_fullstack.md) | Auditoría forense *verbatim* de la playlist de **Soy Dalto** (11 videos, `82h 48m`, transcripciones y bugs en GitHub) + curso Docker 2026. | **Solo** si el usuario consulta por qué se descartó un curso concreto de Soy Dalto. |
| **3** | [`./artefactos/03_ruta_maestra_fullstack_sesion_previa.md`](./artefactos/03_ruta_maestra_fullstack_sesion_previa.md) | Respaldo histórico *verbatim* de la versión previa de la Ruta Maestra (antes de separar KeepCoding y añadir todas las URLs). | **Solo** para auditoría histórica de cambios de la sesión inicial. |
| **3** | [`./artefactos/04_auditoria_keepcoding_fullstack.md`](./artefactos/04_auditoria_keepcoding_fullstack.md) | Auditoría forense *verbatim* del PDF oficial de **KeepCoding** (*Actualizado a julio de 2026*, 19 págs., 760 h, 13 módulos) y comparativa con Lexpin. | **Solo** si el usuario vuelve a evaluar KeepCoding, Lexpin u otro bootcamp síncrono. |
| **3** | [`./artefactos/05_ruta_maestra_fullstack_final.md`](./artefactos/05_ruta_maestra_fullstack_final.md) | Copia *verbatim* del artefacto final limpio de la Ruta Maestra entregado al cierre de la sesión. | **Solo** como referencia de respaldo del artefacto original. |
