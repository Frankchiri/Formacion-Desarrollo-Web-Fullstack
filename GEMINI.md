# GEMINI.md — Contexto General e Índice de Carga Bajo Demanda

> **Propósito de este archivo:** Punto de entrada ligero (*Nivel 0*) para agentes de IA. Contiene el perfil estable del proyecto y un **índice de rutas bajo demanda** para economizar ventana de contexto.
> - **Para el estado vivo actual** (semana, curso en curso, minuto/lección exacta y puntos débiles), carga siempre [`./STATE.md`](./STATE.md).
> - **Para prácticas activas y rúbricas**, carga [`./TASK.md`](./TASK.md).
> - **NO cargues los archivos de `./artefactos/` salvo que el usuario pregunte explícitamente por las auditorías históricas.**

---

## 1. Resumen Ejecutivo del Proyecto y Perfil del Usuario

- **Objetivo central:** Formarse como **Desarrollador(a) Web Full Stack de alto nivel técnico** (Lógica de Programación, Estructuras de Datos y Complejidad `Big O`, ecosistema TypeScript, React, Next.js, PostgreSQL, Node.js, NestJS, Testing automatizado, Arquitectura Hexagonal/DDD, Docker, CI/CD e Ingeniería con Agentes de IA) en **34 semanas (~8 meses)**.
- **Preferencias innegociables del usuario:**
  1. **100% formación en video y en español** (pregrabado o en vivo). **Cero cursos basados en lectura.**
  2. **Prioridad absoluta en calidad, profundidad y completitud técnica** por encima del costo.
  3. **Disponibilidad real:** **`4 horas diarias`** de lunes a viernes (`20 h/semana`, divididas en `2 h` de estudio activo en video + `2 h` de práctica deliberada de código) + refuerzo opcional en fines de semana (`2–4 h`).
- **Decisiones estratégicas cerradas (21/12/2026):**
  - Cancelar **Lexpin Online** antes del Mes 2 (aprovechando Internet/HTTP y Bash del Mes 1), descartar **EDteam** como suscripción principal y descartar **KeepCoding** tras auditar su PDF oficial de julio 2026.
- **Stack formativo acordado ("Sin Concesiones"):**
  - **Soy Dalto (`@soydalto`, Gratis):** *Solo* HTML/CSS 2024 y *Docker desde CERO* (nov. 2026 con Estudio 219). *(Trilogía JS 2020–2021 descartada).*
  - **JSCamp — Midudev (`jscamp.dev`, Gratis):** Práctica transversal Full Stack, DOM/XSS, `Zod`, seguridad defensiva en Node y **Playwright E2E**.
  - **DevTalles PRO — Fernando Herrera (`cursos.devtalles.com`):** Columna vertebral práctica (Lógica desde cero `Progra-101`, Git, JS Moderno, TS Moderno, Tailwind, React TS, TanStack Query, Zustand, Shadcn/ui, Next.js, PostgreSQL, Node.js, NestJS, Microservicios, Testing y Clean Architecture — *excluyendo cursos `Legacy -`*).
  - **Commit Academy — BettaTech (`commitacademy.io`):** Base formal de Ciencias de la Computación en video (Lógica Booleana y diseño de algoritmos, Estructuras de Datos y Análisis de Algoritmos / Complejidad `Big O`).
  - **MoureDev (`hello-javascript`, Gratis):** Gimnasio práctico de `~120` katas graduadas de lógica con funciones puras en Node.js ES6+ *(excluyendo su curso de lógica en Python)*.
  - **Codely Pro (`codely.com`):** Capa de ingeniería Mid/Senior (Arquitectura CSS/Tailwind, TS Avanzado, Testing Frontend, TDD, Arquitectura Hexagonal, DDD en TypeScript, Caché/Transacciones, GitHub Actions, Observabilidad y Agent Harnesses).

---

## 2. Índice de Carga Bajo Demanda (Economía de Contexto)

Lee **únicamente** el fichero que corresponda a la tarea actual:

| Nivel | Ruta relativa | Qué contiene | Cuándo cargarlo en contexto |
|---:|---|---|---|
| **1** | [`./STATE.md`](./STATE.md) | **Única Fuente de Verdad (Ruta + Progreso):** cronograma de 34 semanas, URLs verificadas de plataformas y cursos (`1 curso = 1 fila`), minuto/lección exacta, suscripciones y radar de puntos débiles. | **Al iniciar cualquier sesión diaria** para consultar enlaces, saber dónde retomar o actualizar avance. |
| **1** | [`./TASK.md`](./TASK.md) | **Prácticas activas asignadas *just-in-time***, requisitos, rúbricas compartidas (IA + Asesor Senior) e historial de entregas aprobadas. | Al asignar, trabajar o revisar prácticas de curso. |
| **1** | [`./RULES.md`](./RULES.md) | Reglas innegociables pedagógicas, técnicas (`TypeScript strict`, testing, seguridad), anti-*tutorial hell* y cursos prohibidos (`Legacy`). | Antes de recomendar recursos, revisar código o diseñar ejercicios/proyectos. |
| **1** | [`./AGENTS.md`](./AGENTS.md) | Protocolo operativo del agente IA (Tutor Socrático, Tech Lead Pre-revisor de PRs y Gestor de `STATE.md`/`TASK.md`). | Al iniciar tutoría técnica, depuración, revisión de prácticas o actualización de estado. |
| **2** | [`./practicas/README.md`](./practicas/README.md) | Convención de carpetas de `./practicas/`, flujo Git por ramas/Pull Requests y plantilla de `REVIEW.md` (IA + Senior). | Al crear, entregar o evaluar una práctica en `./practicas/`. |
| **2** | [`./PROJECT.md`](./PROJECT.md) | Objetivos detallados, síntesis de decisiones sobre plataformas y especificaciones técnicas de los **3 Proyectos Hito**. | Al planificar los Proyectos Hito (Semanas 10, 19 y 34) o revisar el porqué estratégico del plan. |
| **2** | [`./ARCHITECTURE.md`](./ARCHITECTURE.md) | Mapa completo del repositorio, separación `./practicas/` vs. repos de Hitos, niveles de carga y flujo Git. | Al modificar la estructura del repositorio o vincular nuevos proyectos. |
| **3** | [`./artefactos/01_analisis_edteam_fullstack.md`](./artefactos/01_analisis_edteam_fullstack.md) | Auditoría *verbatim* del catálogo completo de **EDteam** (324 cursos, 43 rutas, 89 huérfanos, precios y brechas). | **Solo** si el usuario pregunta detalles específicos sobre cursos o rutas de EDteam. |
| **3** | [`./artefactos/02_analisis_soydalto_fullstack.md`](./artefactos/02_analisis_soydalto_fullstack.md) | Auditoría forense *verbatim* de la playlist de **Soy Dalto** (11 videos, `82h 48m`, transcripciones y bugs en GitHub) + curso Docker 2026. | **Solo** si el usuario consulta por qué se descartó un curso concreto de Soy Dalto. |
| **3** | [`./artefactos/03_ruta_maestra_fullstack_sesion_previa.md`](./artefactos/03_ruta_maestra_fullstack_sesion_previa.md) | Respaldo histórico *verbatim* de la versión previa de la Ruta Maestra (antes de separar KeepCoding y añadir todas las URLs). | **Solo** para auditoría histórica de cambios de la sesión inicial. |
| **3** | [`./artefactos/04_auditoria_keepcoding_fullstack.md`](./artefactos/04_auditoria_keepcoding_fullstack.md) | Auditoría forense *verbatim* del PDF oficial de **KeepCoding** (*Actualizado a julio de 2026*, 19 págs., 760 h, 13 módulos) y comparativa con Lexpin. | **Solo** si el usuario vuelve a evaluar KeepCoding, Lexpin u otro bootcamp síncrono. |
| **3** | [`./artefactos/05_ruta_maestra_fullstack_final.md`](./artefactos/05_ruta_maestra_fullstack_final.md) | Copia *verbatim* del artefacto final limpio de la Ruta Maestra entregado al cierre de la sesión. | **Solo** como referencia de respaldo del artefacto original. |
