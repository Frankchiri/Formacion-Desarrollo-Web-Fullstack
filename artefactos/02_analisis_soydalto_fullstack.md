# Auditoría Técnica y Curricular: Lista de Desarrollo Web de Soy Dalto vs. Ruta Real de Desarrollador Web Full Stack

> [!IMPORTANT]
> **Veredicto ejecutivo:** **NO es viable usar la playlist completa como base cerrada para saltar directamente a React.js, Node.js y Next.js**, ni sus cursos son *"absolutamente completos"* como afirma su marketing. Sin embargo, **SÍ es altamente recomendable hacer una selección quirúrgica (*cherry-picking*) gratuita de ~39 horas** de esta lista (**HTML y CSS 2024**, **Git 2024**, **VS Code 2024**, **SQL 2023** y el bloque **SOLID** de POO) + su nuevo **Curso de Docker (noviembre 2026, `2h 55m`, fuera de la lista)**, **descartando por completo su trilogía de JavaScript (2020–2021)** y complementando **10 bloques de ingeniería Full Stack** que ni esta lista ni el mero trío React/Node/Next cubren por sí solos.

---

## 1. Fuentes Primarias Auditadas (21/12/2026)

Para evitar evaluar cursos únicamente por su miniatura o duración, esta auditoría verificó:
1. **Los 11 videos completos** de la lista `PLE8uP447fYpgOwKgbypiCGSz7veY2MLGb` (*Cursos de Desarrollo Web desde CERO (Completos)*, **`82h 47m 54s` / `298.074 s`**), incluyendo capítulos, descripciones, erratas y **transcripciones habladas completas** (`TimedText ASR`), más los lanzamientos recientes del canal `@soydalto` en 2025–2026 (en especial `aYwcDTJdczQ`, *Curso de DOCKER desde CERO*, del 06/11/2026).
2. **El código fuente íntegro** en `https://github.com/soydalto` (los 15 archivos de `soydalto/curso-de-javascript` y los 79 archivos de `soydalto/Curso_De_Python`), más el paquete descargable de `https://estudio219.com/?curso=docker` (`Dockerfile`, `Dockerfile.multistage`, `compose.yaml`, `compose.dev.yaml`, `compose.test.yaml`, `produccion/compose.yaml`, `Caddyfile` y `pruebas/api.test.mjs`).
3. **Contraste directo al segundo contra EDteam**, cruzado con la investigación verificada en [analisis_edteam_fullstack.md](file:///C:/Users/Madelein/.gemini/antigravity/brain/8aeaec35-b9e7-4116-844f-43e6888b41d4/analisis_edteam_fullstack.md).

---

## 2. Radiografía Completa de la Playlist (`82h 47m 54s`)

La lista no es un plan de estudios diseñado de principio a fin, sino un **compilado heterogéneo de tres épocas y propósitos muy distintos**:

```mermaid
flowchart LR
    PL["Playlist Soy Dalto (11 videos - 82h 47m 54s)"] --> B1["Bloque Aprovechable 2023-2024 (37h 54m - 45.8%)"]
    PL --> B2["Trilogia JS Truncada 2020-2021 (27h 21m - 33.0%)"]
    PL --> B3["Desvio de Stack y Patrocinios (17h 33m - 21.2%)"]
    B1 --> C1["HTML y CSS 2024 (24h 01m)"]
    B1 --> C2["SQL con SQLite 2023 (7h 21m)"]
    B1 --> C3["Git y GitHub 2024 (4h 12m)"]
    B1 --> C4["VS Code 2024 (2h 20m)"]
    B2 --> C5["JS Junior + Mid + Master (Sin ES Modules ni Strict Mode)"]
    B3 --> C6["Python + POO 2023 (12h 21m - Solo rescatar 1h 18m SOLID)"]
    B3 --> C7["Hosting Hostinger 2023 (2h 16m) + Wix Studio 2025 (2h 56m)"]
```

| # | Video ID | Título exacto | Publicación | Duración (`% lista`) | Decisión para Full Stack JS/TS (React/Next/Node) |
|---:|---|---|---|---:|---|
| **01** | `ELSm-G201Ls` | *Curso de HTML y CSS desde CERO (Completo)* | 2024-03-17 | **24:01:02** (29,0%) | **TOMAR (con matices):** Sobresaliente en Flexbox, Grid, Subgrid, Container Queries y lectura de MDN. Saltar promo de hosting (`38m`) y corregir detalles de `<svg>` y ARIA. |
| **02** | `z95mZVUcJ-E` | *Curso de JAVASCRIPT desde CERO (Completo) - Nivel JUNIOR* | 2020-10-19 | **10:00:41** (12,1%) | **DESCARTAR:** Error conceptual grave en `var` vs. globales implícitas, abuso de `prompt`/`document.write` y bugs severos en su repositorio. |
| **03** | `xOinGb2MZSk` | *Curso de JAVASCRIPT desde CERO (Completo) - Nivel MID LEVEL* | 2020-11-20 | **07:56:53** (9,6%) | **DESCARTAR:** DevTools obsoletas (~2016), `25m` en XHR, solo `7m 44s` teóricos de `async/await`, 0 código en GitHub y enlace `soydalto.com` caído. |
| **04** | `nKPbfIU442g` | *Curso de PYTHON desde CERO (Completo)* | 2023-01-22 | **08:06:30** (9,8%) | **OMITIR para stack JS/TS:** Sintaxis básica + CSV/`pandas`/`seaborn`, 0 backend web, 0 `venv` y errores lógicos en ejercicios del repo. |
| **05** | `DFg1V-rO6Pg` | *Curso de SQL desde CERO (Completo)* | 2023-04-01 | **07:21:27** (8,9%) | **TOMAR (como base SQL):** Muy buena práctica de consultas (`JOIN`, subqueries, `GROUP BY/HAVING`, índices) en *Northwind*, limitada a **SQLite** local. |
| **06** | `HtKqSJX7VoM` | *Curso de POO con PYTHON desde CERO (Completo)* | 2023-07-30 | **04:14:12** (5,1%) | **RESCATAR SOLO SOLID (`2:55:38–4:13:23` = `1h 18m`):** El resto es sintaxis específica de Python (`MRO`, dunders, `@property`). |
| **07** | `9ZJ-K-zk_Go` | *Curso de GIT desde CERO (Completo)* | 2024-02-04 | **04:11:47** (5,1%) | **TOMAR:** Muy buena base práctica (`switch`, `restore`, conflictos, `rebase -i` local, `reflog`, Forks y PRs). Complementar `revert`, `stash` y SSH. |
| **08** | `hikoV1Q9EzY` | *Curso de HOSTING desde CERO (Completo)* | 2023-11-29 | **02:15:34** (2,7%) | **DESCARTAR:** Recorrido patrocinado por hosting compartido en Hostinger (hPanel, FTP, WordPress). No sirve para Node.js, Next.js SSR, Docker ni PostgreSQL. |
| **09** | `TbzrOz8HbFM` | *Curso de VISUAL STUDIO CODE desde CERO (Completo)* | 2024-01-07 | **02:20:02** (2,8%) | **TOMAR:** Productividad en editor, búsqueda avanzada, Git UI, debugger, snippets, Emmet y Copilot. |
| **10** | `EbMi1Qj4rVE` | *Curso de JAVASCRIPT desde CERO (Completo) - Nivel Master* | 2021-04-29 | **09:23:19** (11,3%) | **DESCARTAR:** Desubicado en la posición `#10`; `81,5%` son Web APIs sueltas; clase de destructuración cortada por error; `0` ES Modules (`import`/`export`). |
| **11** | `FEkhywMi7rk` | *Aprende a crear páginas web responsive y profesionales sin programar* | 2025-12-11 | **02:56:27** (3,6%) | **DESCARTAR:** Colaboración comercial *no-code* con **Wix Studio**; genera *vendor lock-in* y no enseña ingeniería Full Stack. |

---

## 3. Análisis Forense por Área: Lo Bueno, lo Obsoleto y los Errores de Código

### 3.1 La Paradoja de JavaScript (`27h 20m 53s` en Soy Dalto vs. EDteam): Por qué más duración NO te prepara para React, Node y Next

Tu observación sobre las horas es completamente exacta:

| Bloque comparativo de JavaScript | Cursos y duraciones exactas | Total exacto | Diferencia a favor de Dalto |
|---|---|---:|---:|
| **Trilogía JS de Soy Dalto (2020–2021)** | Junior (`10:00:41`) + Mid Level (`07:56:53`) + Master (`09:23:19`) | **`27:20:53`** | — |
| **EDteam `/frontend/javascript` (núcleo lenguaje + DOM)** | `javascript` (`07:43:19`, 2020) + `js-poo` (`03:45:09`, 2019) + `js-dom` (`05:40:56`, 2023) | **`17:09:24`** | **`+10h 11m 29s`** |
| **EDteam `/frontend/javascript` (los 5 cursos JS puros)** | Núcleo + `codigo-estandarizado-js` (`01:53:52`, 2022) + `testing-js` (`02:52:56`, 2021) | **`21:56:12`** | **`+5h 24m 41s`** |
| **EDteam JS puro + huérfano `ajax`** | 5 cursos JS puros + `ajax` (`02:34:22`, 2022) | **`24:30:34`** | **`+2h 50m 19s`** |

> [!CAUTION]
> **¿Por qué 27,3 horas de JavaScript en Soy Dalto te harán chocar en el minuto 1 de React, Next.js o Node.js?** Porque la serie quedó **inconclusa en abril de 2021** a mitad de un plan de **5 niveles** (*Junior → Mid Level → Master → Senior → Tech Lead*), dejando fuera los pilares del JavaScript modular moderno y arrastrando errores de código que **lanzan `ReferenceError` y `SyntaxError` en cualquier proyecto actual**.

Las transcripciones habladas y el repositorio `https://github.com/soydalto/curso-de-javascript` demuestran cuatro problemas estructurales:

1. **Serie truncada cuyos niveles modernos jamás se publicaron:**
   - En la apertura de JS Junior (`0:50–4:12`) Dalto prometió **5 niveles de JavaScript** más un **Curso de Node.js** y un **Curso de React**. Al cerrar JS Master (`9:19:54–9:22:14`), indicó explícitamente que antes del *Nivel Senior* había que esperar su curso de **Node.js**. Ninguno de esos cuatro cursos (*Node.js*, *React*, *JS Senior*, *JS Tech Lead*) se publicó en más de 5,6 años, y la audiencia cayó un **90,1%** entre Junior (`5,20M` vistas) y Master (`513K` vistas).
   - Además, la lista está mal ordenada: tras JS Mid (`#03`), la reproducción salta a Python (`#04`), dejando JS Master enterrado en el puesto `#10`, mientras el enlace *"SIGUIENTE NIVEL: https://soydalto.com"* de la descripción está caído.

2. **Omisiones fatales para trabajar con React 19, Next.js y Node.js:**
   - **`0` minutos de ES Modules (`import` / `export` / `<script type="module">`):** Verificado en toda la transcripción de `27h 21m` (`0` apariciones de `export`, `0` de `npm`, `0` de `vite` o bundlers). Todo archivo en React, Next.js y Node ESM es un módulo.
   - **Destructuración cortada en edición y nunca reparada (`1m 04s`):** En JS Master (`1:28:19`) Dalto presenta la destructuración y a los 32 segundos (`1:28:51`) el video salta por error al Operador Ternario. En la descripción dejó escrito: *"1.1 Hubo un error y se salteó el video de destructuración, pero no hay de que preocuparse, lo pondremos en el Nivel Senior."* Sin destructuración de objetos y arrays no puedes leer props (`function Card({ title })`) ni hooks (`const [state, setState] = useState()`).
   - **Ausencia de transformación funcional inmutable:** Enseña `filter` y `forEach`, pero **nunca enseña `.reduce()`, `.find()`, `.some()` ni `.every()`**; cuando usa `.map()` una única vez en la hora 27 limpiando cachés de un Service Worker (`8:05:03` de Master), lo describe simplemente como *"un método para recorrer como `forEach`"*, sin enseñar transformación inmutable de arrays a componentes/datos.
   - **Asincronía mínima y sin Event Loop:** `async/await` recibe apenas **`7m 44s`** teóricos (`5:35:03–5:42:47` de Mid) + `18m 25s` con Fetch/Axios. No enseña el **Event Loop** (microtareas vs. macrotareas), `Promise.allSettled`/`race`/`any` ni cancelación con `AbortController`, ni sintaxis ES2020+ (`?.`, `??`, `Map`/`Set`, `structuredClone`, campos privados `#`).

3. **Inflado temático con horas periféricas u obsoletas:**
   - **`7h 39m 09s` (81,5% de JS Master)** se dedican a recorrer APIs del navegador (`Drag & Drop`, `Geolocation`, `FileReader`, `IndexedDB`, `MatchMedia`, `Notifications`, `Web Workers`, `Service Workers`, `Canvas` Paint, `Cookies`).
   - **`4h 23m 43s`** de ejercicios de *"La Historia de Cofla"* usan mayoritariamente `prompt()`, `alert()` y `document.write()`.
   - **`1h 01m 12s`** en JS Mid (`1:06:26–2:07:38`) explica pestañas de Chrome DevTools eliminadas entre 2016 y 2017 (*Resources* y *Timeline*, renombradas hace casi una década a *Application* y *Performance*), más `21m` de métodos de strings obsoletos y `25m` de `XMLHttpRequest`.

4. **Errores conceptuales y bugs verificados en su repositorio oficial (`soydalto/curso-de-javascript`):**
   - **Error conceptual sobre `var` y contaminación de globales implícitas (10 de 14 scripts):** En JS Junior (`3:28:05–3:28:28`, justo antes de presentar funciones flecha en `3:28:35`), afirma erróneamente que omitir `let` dentro de una función *"se convierte en `var`... y hace que esta variable exista en todo el resto del programa"*, confundiendo `var` (alcance de función) con variables globales implícitas en modo no estricto. Por eso declara sin `let`/`const`/`var` variables en casi todo su repo (`img`, `personas`, `alumnos`, `info`, `dineroCofla`, etc.). En React, Next.js y Node ESM —donde `'use strict'` es automático— **ese código lanza `Uncaught ReferenceError`**.
   - **`SyntaxError` subido a GitHub sin probar en navegador (`capitulo 6/problema 1/codigo.js`, línea 24):**
     ```javascript
     div.innerHTML = ...llave; // Uncaught SyntaxError: Unexpected token '...'
     ```
     Editó esa línea al cierre del video (`9:54:08` de Junior) sin refrescar Chrome, hizo su único push a GitHub (`2020-10-18`) y solo dejó una fe de erratas en texto en YouTube (`llave.join(" ")`), sin corregir jamás el repo ni subir los capítulos 7 al 13 prometidos en JS Mid.
   - **Corrupción destructiva de estado por referencias (`capitulo 4/problema 2` y `problema 3`):** En `problema 2/codigo.js` ejecuta `alumnos = informacion[0]; alumnos.shift();`, borrando permanentemente al profesor del objeto original `materias` en memoria; y en `problema 3/codigo.js` (líneas 31 y 38) escribe `programacion: materia['programacion']` (indexando el string `"logica"` o `"quimica"` en vez del objeto `materias`), **sobreescribiendo `materias.programacion` con `undefined`** y provocando `TypeError` en llamadas posteriores.

> [!NOTE]
> **¿Significa esto que JavaScript en EDteam era mejor?** Tampoco como base única: como documentamos en [analisis_edteam_fullstack.md](file:///C:/Users/Madelein/.gemini/antigravity/brain/8aeaec35-b9e7-4116-844f-43e6888b41d4/analisis_edteam_fullstack.md), el curso base `javascript` de EDteam también es de agosto de 2020 y carece de `async/await` y ES Modules en su ruta oficial (aunque al menos evita globales implícitas e incluye ESLint/Prettier y testing). Para el cimiento de JS moderno conviene usar **`es.javascript.info`** + **Full Stack Open** (gratis).

---

### 3.2 HTML y CSS (`24:01:02`, marzo 2024): El mayor acierto de la lista (y sus puntos ciegos reales)

- **Fortalezas verificadas:** Es un curso moderno, extenso y bien estructurado que cubre HTML5 semántico, formularios nativos, Box Model, especificidad, BEM, `<dialog>`, `<details>`, **Flexbox (`1h 52m`)**, **Responsive Design (`1h 30m`: Mobile First, `<picture>`, `srcset`/`sizes`, `@supports`, Container Queries)**, **CSS Grid (`2h 57m`, incluyendo Subgrid)**, **animaciones por scroll (`1h 29m`)**, funciones modernas (`clamp()`, `calc()`, `dvh/svh/lvh`, `color-mix()`, variables CSS), 5 mini-proyectos de maquetación y un excelente segmento final (`23:42:39–23:53:30`) enseñando a leer especificaciones técnicas en **MDN**. Frente a EDteam —cuyo `CSS desde cero (2024)` omitió Flexbox, Grid, `position` y Media Queries—, este curso gratuito de Dalto es **abrumadoramente superior**.
- **Puntos débiles verificados en la transcripción que debes corregir al estudiarlo:**
  1. **Anti-patrón puntual en WAI-ARIA (`8:11:05–8:14:45`):** Aunque enseña bien navegación por teclado, `alt`, `<label>`, lector de pantalla (*ChromeVox*) y *Lighthouse*, asigna erróneamente `role="slider"` + `aria-valuenow/min/max` a un carrusel de imágenes (`role="slider"` es para controles de valor numérico como un control de volumen o rango, nunca un carrusel) y menciona el rol experimental `role="suggestion"`.
  2. **Omisiones concretas:** **`0` minutos dedicados a `<svg>`**, **`0` a `@layer` y CSS Nesting nativo**, **sin repositorio público** de sus 5 proyectos, `18m` reciclados de Emmet (`11:25:13`), `38m` de promoción de hosting compartido (`19:31:07–20:09:16`) y comentarios finales imprecisos (*CSS Image Sprites* y *CSS Houdini*).

---

### 3.3 SQL (`07:21:27`), Git (`04:11:47`), VS Code (`02:20:02`), Python (`12:20:42`), Hosting y Wix Studio

- **SQL (`DFg1V-rO6Pg`, abr 2023):** Muy recomendable para entrenar lógica de consultas relacionales sobre *Northwind* (`SELECT`, `WHERE`, `GROUP BY`, `HAVING`, subconsultas `50m`, `JOIN`s `28m`, `UNION`, normalización e índices). **Límite claro:** trabaja únicamente sobre **SQLite** embebido local (como el propio Dalto aclara en `6:33:38`, sin arquitectura cliente-servidor ni procedimientos almacenados, cerrando con `45m` de scripts Python). Necesitarás dar el salto posterior a **PostgreSQL** real + migraciones + ORM.
- **Git (`9ZJ-K-zk_Go`, feb 2024) y VS Code (`TbzrOz8HbFM`, ene 2024):** Ambos sólidos, modernos y al grano. En Git sí enseña en consola `git rebase -i HEAD~3` (`1:16:48`), `reflog`, resolución de conflictos y flujo con GitHub (Forks y Pull Requests), pero deja fuera **`git revert`** (indispensable para deshacer cambios en ramas compartidas), **`git stash` / `cherry-pick` prácticos**, **rebase entre ramas**, **SSH keys** y **GitHub Actions**.
- **Python (`#04`) y POO con Python (`#06`):** Si tu objetivo es **React + Next.js + Node.js**, estudiar `12h 21m` de sintaxis Python y `pandas`/`seaborn` te desvía de tu meta (además, `soydalto/Curso_De_Python` omite entornos virtuales `venv` usando `sys.path.append("c:\\Users\\...")` y en `ejercicios-2.2.py` su detector de números primos excluye al `2` y devuelve `True` para `0` y `1`). **Rescata únicamente `1h 18m` del bloque conceptual de Principios SOLID (`2:55:38–4:13:23` en `#06`).**
- **Hosting (`#08`) y Wix Studio (`#11`):** Descártalos sin dudar. Uno enseña panel compartido tradicional de Hostinger (FTP/WordPress) y el otro es una colaboración *no-code* con Wix Studio.

---

### 3.4 Joya Gratuita Fuera de la Playlist: *Curso de DOCKER desde CERO* (`aYwcDTJdczQ`, noviembre 2026, `2h 54m 39s`)

> [!TIP]
> Aunque Dalto no agregó este video a la playlist, su **`Curso de DOCKER desde CERO` (`https://www.youtube.com/watch?v=aYwcDTJdczQ`, publicado el 06/11/2026)** —producido junto al equipo técnico de **Estudio 219**— da un salto de calidad técnica enorme frente a sus repositorios de 2020–2023.

La auditoría completa de sus archivos descargables (`estudio219.com/?curso=docker`) confirma prácticas reales de producción sobre una API **Node.js 24 ESM + PostgreSQL 17**:
- Ejecución sin root (`USER node`), `.dockerignore`, `npm ci --omit=dev`, variables obligatorias validadas (`${DB_PASSWORD:?...}`) y `healthcheck`s HTTP y `pg_isready`.
- Separación limpia entre desarrollo (`compose.dev.yaml` con `node --watch`), **suite de tests automatizados de integración en contenedor (`compose.test.yaml` ejecutando `node --test api.test.mjs`)** y producción (`produccion/compose.yaml`).
- **Hardening real en Linux VPS:** puertos internos atados a `127.0.0.1:3000:3000`, `read_only: true`, `cap_drop: ["ALL"]`, `no-new-privileges:true`, límites de CPU/RAM, rotación de logs, proxy inverso HTTPS automático con **Caddy 2**, backups con `pg_dump` y rollback de imágenes. *(Solo ignora la mención comercial al VPS del patrocinador; la arquitectura aplica igual en Hetzner, DigitalOcean, AWS o Railway).*

---

## 4. Qué Más Hace Falta (Más Allá de React, Node y Next) y Dónde Cubrirlo: ¿EDteam o Alternativas?

Pensar que *"playlist de Dalto + React + Node + Next = Full Stack listo para trabajar"* deja abiertos **10 vacíos técnicos eliminatorios** en procesos de selección reales. La siguiente tabla detalla cada competencia faltante, qué parte **sí** puedes cubrir con **EDteam** (rescatando incluso sus mejores cursos *huérfanos* fuera de rutas oficiales) y cuál es la mejor alternativa gratuita o de pago:

| # | Competencia Full Stack indispensable | Evaluación real en EDteam (verificado dic 2026) | Mejor recurso recomendado (Gratis / Pago) |
|---:|---|---|---|
| **1** | **JavaScript Moderno (ES6–ES2026) y Ecosistema Modular** (`'use strict'`, `import/export`, destructuración, `.map/.filter/.reduce` inmutables, Closures, Event Loop, `Promise.all/allSettled`, `AbortController`, `npm`/`pnpm`, Vite, ESLint) | **Insuficiente como base** (`javascript` es de 2020 sin `async/await` ni ES Modules en ruta). *Solo sirven como complemento `codigo-estandarizado-js` (ESLint/Prettier) y el huérfano `npm` (2025, Vite).* | **Gratis:** **`es.javascript.info`** (en español, riguroso y actualizado) + **Full Stack Open** (Partes 0–2, en español) + **Midudev**. |
| **2** | **TypeScript Estricto + Validación de Esquemas (`Zod`)** *(obligatorio hoy en equipos React/Next/Node)* | **Débil** (`typescript` en EDteam es de 2022, dura `3h 15m`, calificación baja **3.98/5**, sin Zod ni tipado full-stack). | **Gratis:** **Total TypeScript** (tutoriales gratuitos de Matt Pocock) + **Midudev** (YouTube). **Pago:** **DevTalles** (Fernando Herrera). |
| **3** | **Tailwind CSS v4 + `<svg>` + Accesibilidad Real (WCAG / WAI-ARIA APG)** | **Desactualizado / Ausente** (`tailwind` es de 2022 con v3.0; `svg` de 2017; **0 cursos de accesibilidad web**). | **Gratis:** Docs oficiales de **Tailwind CSS v4**, **`web.dev/learn/accessibility`** (en español) y patrones oficiales **WAI-ARIA APG**. |
| **4** | **React 19 Profundo + Estado (`Zustand` / `TanStack Query`) + Formularios (`React Hook Form` + `Zod`)** | **Solo como intro rápida:** `react` (`5h 13m`, 2026) y `estado-react` (`2h 35m`, 2026) están al día pero su Módulo 6 de formularios tiene **0 clases**, y la ruta rellena con cursos de 2021–2022. | **Gratis:** **`es.react.dev/learn`** (interactivo oficial) + **Full Stack Open** (Partes 1, 2, 6, 7). **Pago:** **DevTalles** (React de cero a experto). |
| **5** | **Next.js Moderno (App Router, RSC, Server Actions, SSR/ISR, Caching, Middleware)** | **Solo como intro rápida:** `next` (`4h 02m`, abr 2026, Next 16 + Supabase SSR). Buen vistazo inicial, corto para producción compleja. | **Gratis:** Curso oficial **`nextjs.org/learn`** + proyectos prácticos de **Midudev**. **Pago:** **DevTalles** (Next.js App Router). |
| **6** | **Backend Profesional en Node.js: Arquitectura HTTP/REST, `Express`/`Fastify`, `NestJS`, Colas y Eventos** | **SÍ destaca si ignoras su ruta vieja y tomas sus HUÉRFANOS:** `nodejs` (2023) + huérfanos **`nest` (2024, `6h 49m`)**, **`microservicios-nest` (2024, `6h 27m`: RabbitMQ, Redis Pub/Sub, gRPC)** y **`arquitectura-hexagonal` (2025, `HIGH`)**. *(Evita `express` 2021 y `mern` 2021).* | **Gratis:** **Full Stack Open** (Partes 3–4 y GraphQL Parte 8) + **Midudev** (*Curso de Node.js*) + docs de **NestJS**. **Pago:** **EDteam (esos 4 cursos)** o **DevTalles** (Node + NestJS). |
| **7** | **Persistencia de Producción: `PostgreSQL` servidor, ORM (`Prisma` / `Drizzle`), Migraciones, `Redis` (caché/rate-limit) y NoSQL** | **Parcialmente fuerte:** Muy buenos **`postgresql` (2023, `7h 39m`)** y el huérfano **`supabase` (2025: Postgres, migraciones y RLS)**. **Faltan 100%:** **Prisma/Drizzle**, **Redis caché** y **MongoDB dedicado**. | **SQL:** **EDteam (`postgresql` + `supabase`)** o docs oficiales. **ORM / Caché / NoSQL (Gratis):** Guías de **Prisma / Drizzle**, **Redis University** y **MongoDB University**. |
| **8** | **Autenticación, Autorización (RBAC) y Seguridad Web Defensiva (OWASP Top 10)** (Cookies `HttpOnly`/`SameSite`, JWT con rotación, OAuth2/OIDC, CORS, CSRF, XSS, CSP, `argon2`/`bcrypt`, Rate Limiting) | **NO (Brecha crítica en ambos):** EDteam orienta seguridad a hacking ofensivo; en defensa de código solo tiene el huérfano corto `jwt` (`1h 10m`). | **Gratis:** **OWASP Cheat Sheet Series** (Auth, Session Management, REST Security, CSRF/XSS) + guías de **Better Auth / Auth.js** + **The Odin Project / Full Stack Open**. |
| **9** | **Testing Automatizado (Pirámide Completa)** (`Vitest`, `React Testing Library`, `Supertest` + `Testcontainers`, `Playwright` E2E) | **Parcial:** Excelente su nuevo **`playwright` (2026, `2h 08m`)** y `Supertest`+`Testcontainers` en `arquitectura-hexagonal`. **Faltan 100%:** **Vitest** y **React Testing Library**. | **Gratis:** **Full Stack Open** (Partes 4 y 5 cubren testing backend, React Testing Library y Playwright). *Complementable con `playwright` (2026) de EDteam.* |
| **10** | **Linux CLI, Docker, CI/CD (`GitHub Actions`), Cloud/HTTPS y Observabilidad (`Sentry`, logs `pino`)** | **Buena en infra (con huérfanos); 0 en Observabilidad:** Sirven `terminal-linux` (gratis), `docker` (2024), `aws` (2023) y huérfanos **`github-actions` (2025)**, **`deploy` (2023)** y **`terraform` (2025)**. | **Gratis:** `terminal-linux` (gratis en EDteam) + **Docker nov 2026 de Soy Dalto (`aYwcDTJdczQ`)** + **Full Stack Open** (Parte 11 CI/CD) + docs de **Sentry** y **Pino**. |

---

## 5. Ruta Híbrida Recomendada (Paso a Paso y Sin Horas Perdidas)

```mermaid
flowchart TD
    F1["Fase 1: Base Gratuita Rescatada de Soy Dalto (~39h de la lista)"] --> F2["Fase 2: Cimiento Real JS ES6-ES2026 + TypeScript + Zod"]
    F2 --> F3["Fase 3: Frontend Profesional (Tailwind v4 + React 19 + Next.js + Vitest/RTL)"]
    F3 --> F4["Fase 4: Backend y Produccion (Node/NestJS + Postgres/Prisma/Redis + OWASP + Docker 2026 + CI/CD)"]
    F4 --> F5["Fase 5: 2 Proyectos Full Stack Propios Desplegados con Tests y HTTPS"]
```

### Fase 1 — Lo que SÍ debes estudiar gratis en Soy Dalto (~39 h de las 82,8 h)
1. **VS Code (`#09`, `2h 20m`)** → configura tu entorno desde el día 1.
2. **HTML y CSS (`#01`, `24h 01m`)** → haz todos los ejercicios escribiendo tú el código; salta el segmento promocional de hosting (`19:31:07–20:09:16`), estudia aparte 1–2 horas de **`<svg>`** en MDN y no uses `role="slider"` para carruseles.
3. **Git y GitHub (`#07`, `4h 12m`)** → complétalo y practica aparte `git revert`, `git stash` y llaves SSH.
4. **SQL (`#05`, `7h 21m`)** → domina consultas, `JOIN`s, subconsultas y normalización (puedes omitir los últimos `45m` de Python con `sqlite3`).
5. **Principios SOLID (`#06`, solo `2:55:38–4:13:23` = `1h 18m`)** → base limpia de diseño orientado a objetos desacoplado.

### Fase 2 — Tu verdadero puente hacia frameworks: JS Moderno + TypeScript
- Estudia **`es.javascript.info`** (capítulos de Fundamentos en modo estricto, Objetos/Destructuración, Métodos funcionales de Arrays, Promesas/`async-await`/Event Loop, Módulos `import`/`export` y Fetch/`AbortController`) practicando con **Node.js + Vite + ESLint**.
- Suma **TypeScript estricto + `Zod`** antes de entrar a Next.js o NestJS (Total TypeScript / Midudev gratis, o DevTalles si prefieres video estructurado de pago).

### Fase 3 — Frontend React 19 + Next.js App Router
- **Tailwind CSS v4** + fundamentos correctos de **Accesibilidad (`web.dev/learn/accessibility`)**.
- **React 19 (`es.react.dev/learn` + Full Stack Open Partes 1–2, 5–7 / DevTalles):** Hooks, estado global (`Zustand`), estado asíncrono (`TanStack Query`), formularios (`React Hook Form` + `Zod`) y tests unitarios/componentes con **`Vitest` + `React Testing Library`**.
- **Next.js (`nextjs.org/learn`):** App Router, Server Components, Server Actions, SSR/ISR, Middleware y SEO.

### Fase 4 — Backend Node/NestJS, PostgreSQL Real, Seguridad y Despliegue
- **Node.js + REST + NestJS:** Full Stack Open (Partes 3–4) / DevTalles; o si tienes **EDteam**, aprovecha `nodejs` + sus cursos huérfanos **`nest`**, **`microservicios-nest`** y **`arquitectura-hexagonal`**.
- **Datos y Caché:** Pasa de SQLite a **PostgreSQL** (`postgresql` y `supabase` en EDteam son excelentes apoyos) + ORM **Prisma** o **Drizzle** (migraciones y transacciones) + **Redis** (caché y *rate limiting*).
- **Seguridad Web Defensiva (OWASP Top 10):** Hashing `argon2`/`bcrypt`, cookies `HttpOnly`/`Secure`/`SameSite`, OAuth 2.0 / Better Auth, CORS, CSRF, XSS/CSP y validación estricta en backend.
- **Contenedores, Testing E2E, CI/CD y Observabilidad:**
  - Toma gratis el **`Curso de DOCKER desde CERO` (`aYwcDTJdczQ`, nov 2026, `2h 55m`)** en el canal de Soy Dalto con su repositorio de Estudio 219 (Node 24 + Postgres 17 + Caddy HTTPS).
  - Añade **`Supertest` + `Playwright`** (Full Stack Open Parte 5 o `playwright` 2026 de EDteam), **GitHub Actions** (Full Stack Open Parte 11 o huérfano `github-actions` 2025 de EDteam) e instrumentación con **Sentry + Pino**.

> [!WARNING]
> **¿Cuándo vale la pena pagar EDteam dentro de este plan?**
> - **Si NO tienes suscripción activa en EDteam:** **No necesitas comprarla** para este stack. Con los ~42 h rescatadas de Soy Dalto (incluyendo Docker 2026) + **`es.javascript.info`** + **Full Stack Open (en español)** + **`es.react.dev` / `nextjs.org/learn`** (o cursos puntuales en **DevTalles** si prefieres 100% video en español para TS/React/Next/Nest) obtendrás una formación mucho más sólida y cohesiva.
> - **Si YA tienes suscripción activa en EDteam:** Amortízala tomando exclusivamente `terminal-linux`, `codigo-estandarizado-js`, `postgresql`, `nodejs`, `playwright` (2026), los vistazos rápidos `react`/`estado-react`/`next` (2026) y buscando por URL directa los **huérfanos** `npm`, `supabase`, `nest`, `microservicios-nest`, `arquitectura-hexagonal`, `github-actions` y `deploy`.
