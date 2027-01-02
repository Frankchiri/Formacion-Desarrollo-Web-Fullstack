# RULES.md — Reglas Innegociables Pedagógicas, Curriculares y Técnicas

Estas reglas recogen las decisiones explícitas acordadas con el usuario y gobiernan tanto el plan de estudio como el código que se construya a lo largo de las 66 semanas.

---

## 1. Reglas de Selección de Contenidos y Formato

1. **Exclusivamente Video en Español:** Toda recomendación de curso, taller o refuerzo externo debe ser **en formato video (pregrabado o en vivo) y en idioma español**. Quedan descartados los cursos basados en lectura (como *Full Stack Open*, *The Odin Project* o tutoriales solo texto). *(La documentación oficial solo se usa como diccionario puntual de consulta de 2 minutos ante cambios de API, nunca como curso de estudio).*
2. **Calidad y Completitud sobre Precio:** Nunca sacrificar profundidad arquitectónica ni buenas prácticas por ahorrar unos dólares usando un recurso superficial o desactualizado.
3. **Prohibición Estricta de Cursos `Legacy` y Material Descartado:**
   - **En DevTalles (`cursos.devtalles.com`):** Prohibido cursar cualquier título que comience con **`Legacy -`** (p. ej., *Legacy - React con Javascript [520 lecciones]*, *Legacy - TypeScript [115 lecciones]*, *Legacy - Node [287 lecciones]*, *Legacy - Next.js PagesRouter*, *Legacy - GIT+GitHub [119 lecciones]*). Usar siempre las URLs exactas verificadas en [`./STATE.md`](./STATE.md).
   - **En Soy Dalto (`@soydalto`):** Prohibido usar su trilogía de *JavaScript Junior / Mid / Master (2020–2021)* (carece de ES Modules, corta destructuración, usa globales implícitas incompatibles con `'use strict'` y contiene bugs en su repositorio), así como sus videos de *Python desde CERO (2023)*, *Hosting compartido* y *Wix Studio*. De Soy Dalto **solo** están aprobados *HTML y CSS desde CERO (2024)* y *Docker desde CERO (nov. 2026)*.
   - **Separación estricta de stacks por etapa y antipatrones prohibidos:**
     - **Semanas 1 a 45 (Bloques 1 a 5 — Full Stack TypeScript):** Prohibido mezclar WordPress, PSeInt o **cualquier curso/ejercicio en Python antes de la Semana 46** (en el Bloque 2 queda descartado el curso *Lógica de Programación Desde Cero* de MoureDev `TdITcVD64zI` por codificar en Python y se usan exclusivamente las katas en Node ES6+ de `hello-javascript`; `mouredev/Hello-Python` se reserva como apoyo desde `S46`). También se descarta copiar el estilo de resolución de los videos `#34–#43` de JonMircha (`console.info`/`console.warn` dentro de ternarios anidados en `<script>` inline sin `return` ni ES Modules).
     - **Semanas 46 a 59 (Bloque 6 — Python AI/Data Engineering):** **Prohibido instalar `Anaconda` / `Miniconda`** (todo entorno `.venv`, paquete y sesión de `Jupyter` se gestiona exclusivamente con **`uv`**), prohibido usar `ChromaDB` local en disco para datos de clientes en producción (usar siempre **`PostgreSQL + pgvector`** con `tenant_id`), y `n8n` queda restringido a conectores periféricos (la lógica core vive siempre en código propio versionado en `FastAPI`/`LangGraph`/`NestJS`).

---

## 2. Reglas Diarias Anti-"Tutorial Hell" (`3 h/día` Lun–Vie + Horas de Proyecto Aparte)

1. **Separación Estricta Estudio en Vivo (`15 h/sem`) vs. Proyectos sin Video (`+6 a 10 h/sem` aparte):**
   - **Lunes a viernes (`7:00 pm – 10:00 pm`, `3 h/día` = tope `15,0 h/semana`):** Dedicadas exclusivamente a visualización activa de videos en español con VS Code abierto, escribiendo manualmente el código y resolviendo en vivo los ejercicios de clase. Ningún bloque semanal supera el tope de `15,0 h`.
   - **Horas adicionales y aparte (`+6 a 10 h/semana`):** Ningún módulo se considera dominado solo siguiendo clases. Las entregas de `./practicas/` definidas en [`./TASK.md`](./TASK.md) y los **4 Proyectos Hito** se construyen desde cero en horas separadas con el reproductor cerrado.
2. **Prohibición de Clones en el Portafolio:** Los proyectos guiados dentro de los cursos (*DevJobs*, *TesloShop*, etc.) son ejercicios de práctica interna. Los **4 Proyectos Hito (Semanas 16, 29, 59 y 66)** deben resolver problemas originales (orientados a una **AI First Business Growth Agency** y servicios B2B reales definidos por el usuario) y construirse en repositorios independientes dentro de `C:\Users\Madelein\Proyectos\`.
3. **Política de Uso de IA durante el Aprendizaje:**
   - **Semanas 1 a 63:** Prohibido el *"vibe coding"* (pedirle a un LLM o agente que genere componentes, endpoints, pipelines de datos o ejercicios enteros). El usuario escribe manualmente el 100% de su código TypeScript y Python (incluidos los grafos de `LangGraph` y servidores `MCP` del Bloque 6); la IA solo actúa como tutor socrático o pre-revisor de Pull Requests.
   - **Semanas 64 a 66:** Uso profesional de agentes de código (*Spec-Driven Development / Agent Harnesses*), donde la IA jamás escribe sin especificación previa, tipado estricto, linters (`ESLint` / `ruff`) y tests automatizados (`Vitest` / `Playwright` / `Pytest`) que validen el resultado.

---

## 3. Estándares Técnicos para Todos los Proyectos de Código

A partir del Bloque 2 (y del Bloque 6 para Python), todo proyecto práctico y entregable de portafolio debe cumplir:

1. **TypeScript Estricto y Funciones Puras en Lógica:** `strict: true` en `tsconfig.json`, `noImplicitAny`, `strictNullChecks`, cero uso de `any` (usar `unknown` + *type narrowing* o validación con `Zod`). En katas y lógica de dominio, toda función debe retornar valores (`return`) con cláusulas de guarda limpias (nunca usar `console.log` como sustituto de retorno ni ternarios anidados con efectos secundarios).
2. **Módulos y Tooling Moderno (JS/TS):** ES Modules (`import`/`export`) en frontend y backend, **Vite** (o Next.js App Router) en frontend, **ESLint** activo desde el primer commit y gestión de dependencias con lockfile auditado (`pnpm-lock.yaml`).
3. **Python Moderno, Ingeniería de Datos y Pipelines Agénticos (desde Semana 46 / Bloque 6):**
   - Python `3.12+` gestionado exclusivamente con **`uv`** (`.venv`, `pyproject.toml` y `uv.lock`; **cero `Anaconda`**), `Type Hints` estrictos en todas las firmas, linter/formateador **`ruff`**, validación de contratos con **`Pydantic v2`**, migraciones **`Alembic` + `PostgreSQL`** y suite de tests en **`Pytest`**.
   - Procesamiento tabular eficiente (**`Polars 1.x`** con `LazyFrame` y `Parquet` para cruces multi-fuente sin saturar RAM en VPS) y modelos clásicos reproducibles con `Scikit-Learn` antes de escalar llamadas costosas a LLMs.
   - Guardrails agénticos B2B obligatorios: vectores multi-cliente en **`PostgreSQL + pgvector`** filtrados por `tenant_id`, grafos de **`LangGraph`** con `recursion_limit`, *timeouts* y límites de gasto/tokens por ejecución, servidores **`MCP`** con autenticación/autorización explícita y trazabilidad de costos.
4. **Accesibilidad y UI Semántica:** HTML5 semántico antes que `<div>` genéricos; nunca inventar roles WAI-ARIA incorrectos (como `role="slider"` en carruseles); usar primitivos probados (*Shadcn/ui* / Radix) y contraste accesible (`oklch`).
5. **Seguridad Defensiva por Defecto (OWASP):**
   - Validación de esquemas en todas las fronteras de entrada (DTOs en NestJS / `Zod` en TS / `Pydantic v2` en FastAPI).
   - Hashing robusto de contraseñas (`bcrypt`/`argon2`), tokens de sesión en **Cookies `HttpOnly` + `Secure` + `SameSite`** (evitar guardar JWT sensibles en `localStorage`).
   - Consultas parametrizadas / ORMs tipados (cero concatenación SQL), `CORS` restrictivo, webhooks firmados, cabeceras seguras y secretos validados por variables de entorno (nunca subidos a Git).
6. **Testing y CI/CD:** Ningún Proyecto Hito (2, 3 y 4) se da por terminado sin pruebas automatizadas corriendo en **GitHub Actions** en cada push/Pull Request (`ESLint` + `Vitest`/`Playwright` en TS; `ruff` + `Pytest` en Python).
