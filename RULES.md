# RULES.md — Reglas Innegociables Pedagógicas, Curriculares y Técnicas

Estas reglas recogen las decisiones explícitas acordadas con el usuario y gobiernan tanto el plan de estudio como el código que se construya a lo largo de las 34 semanas.

---

## 1. Reglas de Selección de Contenidos y Formato

1. **Exclusivamente Video en Español:** Toda recomendación de curso, taller o refuerzo externo debe ser **en formato video (pregrabado o en vivo) y en idioma español**. Quedan descartados los cursos basados en lectura (como *Full Stack Open*, *The Odin Project* o tutoriales solo texto). *(La documentación oficial solo se usa como diccionario puntual de consulta de 2 minutos ante cambios de API, nunca como curso de estudio).*
2. **Calidad y Completitud sobre Precio:** Nunca sacrificar profundidad arquitectónica ni buenas prácticas por ahorrar unos dólares usando un recurso superficial o desactualizado.
3. **Prohibición Estricta de Cursos `Legacy` y Material Descartado:**
   - **En DevTalles (`cursos.devtalles.com`):** Prohibido cursar cualquier título que comience con **`Legacy -`** (p. ej., *Legacy - React con Javascript [520 lecciones]*, *Legacy - TypeScript [115 lecciones]*, *Legacy - Node [287 lecciones]*, *Legacy - Next.js PagesRouter*, *Legacy - GIT+GitHub [119 lecciones]*). Usar siempre las URLs exactas verificadas en [`./STATE.md`](./STATE.md).
   - **En Soy Dalto (`@soydalto`):** Prohibido usar su trilogía de *JavaScript Junior / Mid / Master (2020–2021)* (carece de ES Modules, corta destructuración, usa globales implícitas incompatibles con `'use strict'` y contiene bugs en su repositorio), así como sus videos de *Hosting compartido* y *Wix Studio*. De Soy Dalto **solo** están aprobados *HTML y CSS desde CERO (2024)* y *Docker desde CERO (nov. 2026)*.
   - **Sin desvíos de stack ni antipatrones en Lógica:** No mezclar WordPress, no-code, PSeInt ni cursos en Python en mitad de la ruta Full Stack TypeScript (queda descartado el curso *Lógica de Programación Desde Cero* de MoureDev `TdITcVD64zI` por codificar en Python; de MoureDev solo se usan las katas en Node ES6+ de `hello-javascript`). También se descarta copiar el estilo de resolución de los videos `#34–#43` de JonMircha (`console.info`/`console.warn` dentro de ternarios anidados en `<script>` inline sin `return` ni ES Modules).

---

## 2. Reglas Diarias Anti-"Tutorial Hell" (`4 horas/día`)

1. **Regla `40 / 60` (`2 h` estudio activo + `2 h` práctica sin video):** Ninguna sesión diaria se considera completada solo mirando videos. Por cada bloque de teoría/demostración debe existir práctica escrita desde cero con el reproductor pausado o cerrado.
2. **Prohibición de Clones en el Portafolio:** Los proyectos guiados dentro de los cursos (*DevJobs*, *TesloShop*, etc.) son ejercicios de práctica interna. Los **3 Proyectos Hito (Semanas 10, 19 y 34)** deben tener un dominio de negocio original definido por el usuario y construirse en repositorios independientes dentro de `C:\Users\Madelein\Proyectos\`.
3. **Política de Uso de IA durante el Aprendizaje:**
   - **Semanas 1 a 31:** Prohibido el *"vibe coding"* (pedirle a un LLM que genere componentes, endpoints o ejercicios enteros). El usuario escribe el 100% de su código; la IA solo actúa como tutor socrático o revisor de Pull Requests.
   - **Semanas 32 a 34:** Uso profesional de agentes de código (*Spec-Driven Development / Agent Harnesses*), donde la IA jamás escribe sin especificación previa, tipado estricto, linters y tests automatizados que validen el resultado.

---

## 3. Estándares Técnicos para Todos los Proyectos de Código

A partir del Bloque 2, todo proyecto práctico y entregable de portafolio debe cumplir:

1. **TypeScript Estricto y Funciones Puras en Lógica:** `strict: true` en `tsconfig.json`, `noImplicitAny`, `strictNullChecks`, cero uso de `any` (usar `unknown` + *type narrowing* o validación con `Zod`). En katas y lógica de dominio, toda función debe retornar valores (`return`) con cláusulas de guarda limpias (nunca usar `console.log` como sustituto de retorno ni ternarios anidados con efectos secundarios).
2. **Módulos y Tooling Moderno:** ES Modules (`import`/`export`) en frontend y backend, **Vite** (o Next.js App Router) en frontend, **ESLint** activo desde el primer commit.
3. **Accesibilidad y UI Semántica:** HTML5 semántico antes que `<div>` genéricos; nunca inventar roles WAI-ARIA incorrectos (como `role="slider"` en carruseles); usar primitivos probados (*Shadcn/ui* / Radix) y contraste accesible.
4. **Seguridad Defensiva por Defecto (OWASP):**
   - Validación de esquemas en todas las fronteras de entrada (DTOs en NestJS / `Zod`).
   - Hashing robusto de contraseñas (`bcrypt`/`argon2`), tokens de sesión en **Cookies `HttpOnly` + `Secure` + `SameSite`** (evitar guardar JWT sensibles en `localStorage`).
   - Consultas parametrizadas / ORMs tipados (cero concatenación SQL), `CORS` restrictivo, cabeceras seguras y secretos validados por variables de entorno (nunca subidos a Git).
5. **Testing y CI/CD:** Ningún Proyecto Hito (2 y 3) se da por terminado sin pruebas automatizadas corriendo en **GitHub Actions** en cada push/Pull Request.
