# Auditoría Forense del Plan de Estudios Oficial de KeepCoding (*Desarrollo Web Full Stack Bootcamp · Actualizado a Julio de 2026*)

> [!IMPORTANT]
> **Veredicto técnico independiente del precio:** Incluso ignorando su costo comercial (~**6.950 €** tarifa estándar / ~**3.475 €** con beca del 50%) y evaluando **exclusivamente calidad, actualización y completitud técnica**, el folleto oficial del *Desarrollo Web Full Stack Bootcamp* de **KeepCoding** (`760h · 9,5 meses · 13 módulos · Actualizado a julio de 2026`) presenta **recortes curriculares y ausencias técnicas críticas** frente a lo que hoy exige el mercado para un desarrollador Full Stack en el ecosistema TypeScript / React / Next.js / Node.js.

---

## 1. Ficha Técnica Verificada del Documento Oficial Auditado

- **Programa:** *Desarrollo Web Full Stack Bootcamp* — KeepCoding (`keepcoding.io`).
- **Versión del documento:** Folleto oficial de **19 páginas**, pie de página pág. 18: *"Actualizado a julio de 2026"*.
- **Extensión declarada:** **760 horas** en **9,5 meses** (**13 módulos** en total, pág. 18), incluyendo **casi 2 meses de periodos vacacionales** (*1 semana en Semana Santa + 1 mes completo en agosto + 2 semanas en Navidad*, pág. 18).
- **Cadencia de los módulos especializados (pág. 6):** Módulos en directo de **3 semanas** cada uno (**2 semanas de clases en directo + 1 semana de asimilación** con práctica individual).

---

## 2. Lo que KeepCoding SÍ Hace Muy Bien (Fortalezas Reales del Programa)

Sería injusto descartar todo el programa; la auditoría de las 19 páginas confirma **3 aciertos claros** (todos ellos rescatados e incorporados en nuestra [Ruta Maestra Full Stack](file:///C:/Users/Madelein/Proyectos/ruta-maestra-fullstack/RUTA_MAESTRA_FULLSTACK.md)):

1. **Docentes en activo, simulación Scrum en equipo y red corporativa en España (págs. 5–6 y 15–17):**
   - El valor diferencial real de KeepCoding no está en un temario secreto, sino en la presión externa de entregas semanales, el **Proyecto Final en equipo bajo Scrum** y su bolsa de talento para quienes buscan inserción laboral presencial/híbrida dentro de España.
2. **Módulo 8 — *Desarrollo Backend avanzado con Node.js* (pág. 12):**
   - Incluye temas prácticos de ingeniería backend que muchos cursos introductorios omiten: **procesamiento asíncrono de tareas pesadas con colas de tareas** (redimensión de imágenes y envío de correos), **internacionalización (i18n)**, **WebSockets** y documentación de APIs con **OpenAPI y Swagger**.
3. **Módulo 10 — *Adversarial Programming* (pág. 13):**
   - Introduce una mentalidad muy moderna y valiosa para 2026: no confiar ciegamente en que un LLM *"tenga cuidado"*, sino construir **modelos de amenazas, defensa en profundidad, barreras deterministas y contención (*containment integrity*)** alrededor de agentes de IA (*M0 a M9 Capstone*).

---

## 3. Las 6 Falencias y Contradicciones Técnicas Detectadas en el PDF Oficial

Al contrastar la portada (pág. 1), el cuadro docente (pág. 5) y los 13 módulos reales del plan de estudios (págs. 7–14), quedan expuestas **6 debilidades estructurales**:

| # | Hallazgo verificado con página exacta del PDF | Impacto real en tu perfil técnico | Cómo se corrige en la Ruta Maestra |
|---:|---|---|---|
| **1** | **Promesa incumplida en DevOps y Cloud:** La portada (pág. 1) afirma: *"También serás capaz de desplegar tus aplicaciones en el cloud con DevOps y Cloud Computing"*. Sin embargo, al revisar los **13 módulos reales (págs. 7–13)** hay **`0` módulos de Docker, `0` de AWS/GCP/Cloud y `0` de administración VPS Linux / HTTPS**. *Integración Continua con GitLab* quedó relegada a una sesión puntual dentro de *Extra: Master Classes* (pág. 14). | Terminarías el bootcamp sin saber contenerizar aplicaciones multicapa (`Node + PostgreSQL`), endurecer un servidor Linux con proxy inverso HTTPS ni configurar pipelines reales de CI/CD en GitHub Actions. | Cursos completos dedicados en video de **Docker + VPS Linux + Caddy HTTPS** (Soy Dalto/Estudio 219 + DevTalles) e **Integración Continua con GitHub Actions** (Codely + JSCamp). |
| **2** | **Eliminación silenciosa de 3 módulos clave (pág. 5 vs. págs. 7–13):** En la pág. 5 siguen impresas las fichas de Eduardo Aguilar (*Módulo 'Desarrollo Frontend con JavaScript'*) y Nauel Gómez (*Módulos 'FrontEnd Pro' y 'Testing con JavaScript'*), pero **ninguno de esos 3 módulos existe ya en el plan de estudios (págs. 7–13)**. | **a)** Salto sin módulo dedicado a **DOM, eventos del navegador y Fetch en JS nativo** entre Módulo 2 (sintaxis JS pura, pág. 9) y Módulo 7 (React, pág. 11).<br>**b)** **Testing pierde su módulo propio** en JS/TS y queda reducido a una mención de TDD en Python (pág. 8) y **un solo bullet ("Testing")** al final del Módulo 9 (pág. 12), sin Playwright E2E ni testing de APIs en Node. | *JavaScript Moderno* (`229 lecc.`) + *JSCamp Mód. 03* (DOM/Eventos/Fetch/XSS) + bloque completo de **Testing** (*Testing Intro*, *Testing en Frontend* y *TDD* en Codely + *NestJS Testing E2E* en DevTalles + *Playwright* en JSCamp). |
| **3** | **Compresión extrema de Next.js, Redux, React Avanzado y Testing en 2 semanas de clase (Módulo 9, pág. 12):** Como cada módulo tiene 2 semanas lectivas y 1 de práctica (pág. 6), el Módulo 9 comprime en ese espacio `<Suspense />`, formularios, manejo avanzado de estado con **Redux**, **todo Next.js** (*components, router, fetching data, streaming, server functions*) y **Testing**. | Dedicar apenas una fracción de 2 semanas a **Next.js** impide dominar con solvencia App Router, Server Components, Server Actions, estrategias de caché, SSR/ISR, middleware y arquitectura de producción. | Curso íntegro dedicado de **423 lecciones** (*Next.js: El framework de React para producción* en DevTalles) separado de las **452 lecciones** de *React en TypeScript*. |
| **4** | **Herramientas desactualizadas en Módulo 6 (*TypeScript*, pág. 11) y ausencia de Tailwind CSS:** La pág. 11 contiene un error de edición (copia literalmente el objetivo de Node/MongoDB del Módulo 5) y agrupa en 2 semanas **TypeScript + `SASS / SCSS` + `JS Bundlers: Parcel`**. En todo el PDF hay **`0` menciones a `Tailwind CSS` y `Vite`**, y en estado de React se prioriza **Redux** (págs. 11–12) sin cubrir **TanStack Query** ni **Zustand**. | *Parcel* tiene adopción marginal frente a *Vite*; desconocer *Tailwind CSS*, componentes accesibles tipo *Shadcn/ui* y gestores modernos como *TanStack Query* + *Zustand* resta competitividad directa en ofertas React/Next.js actuales. | **Vite** desde JS básico + *TailwindCSS* (DevTalles + Codely) + *Shadcn/ui* (`74 lecc.`) + *TanStack Query* (`83 lecc.`) + *Zustand* (`78 lecc.`) + *TypeScript Moderno y Avanzado* (DevTalles + Codely). |
| **5** | **Backend desconectado del estándar empresarial TypeScript + NestJS + ORM SQL:** Dedica los 2 primeros módulos de base a **Python + Jupyter** (págs. 7–8), duplica el temario del *Pre-bootcamp* en el *Módulo 1: Web 101 ("Sin práctica", pág. 8)* y construye el backend en JS plano con Express, `nodemon` y MongoDB (págs. 10 y 12). **`0` NestJS, `0` ORMs tipados (`Prisma`/`TypeORM`) conectados a PostgreSQL, `0` Arquitectura Hexagonal / DDD**. | Aunque enseña PostgreSQL en el Módulo 4 (pág. 10), el backend posterior gira sobre Express/MongoDB sin llevar TypeScript estricto, migraciones SQL con ORM, NestJS ni Arquitectura Limpia/Hexagonal al servidor. | *SQL con PostgreSQL* (`184 lecc.`) conectado en *Node.js* (`391 lecc.`, Clean Architecture + Prisma) y *NestJS* (`228 lecc.` + *Microservicios* `199 lecc.`) + *Arquitectura Hexagonal y DDD en TypeScript* (Codely). |
| **6** | **Subutilización de tu disponibilidad real (`4 h/día`):** El calendario de `9,5 meses` incluye ~7 semanas de vacaciones y un ritmo pensado para ~12 h/semana, además de descuidos editoriales en la pág. 18 (donde pide como requisito técnico *"Sistema operativo: recomendable iOS 16, iPhone XR, iPad o superior"*). | Con **20 a 24 horas semanales** disponibles hoy mismo, esperar apertura de inscripciones y avanzar al ritmo medio de una cohorte duplica innecesariamente tu tiempo hacia la empleabilidad. | Ejecución inmediata en **32 semanas (~7,5 meses)** de estudio denso y práctica deliberada sin tiempos muertos. |

---

## 4. Comparativa Global de las 4 Opciones Evaluadas en la Sesión

| Dimensión | **Lexpin Online** (*Fullstack + IA*) | **KeepCoding** (*PDF Julio 2026*) | **EDteam** (*Catálogo Dic. 2026*) | **Stack Élite "Sin Concesiones"** (*DevTalles PRO + Codely + JSCamp + Dalto selecto*) |
|---|---|---|---|---|
| **Modalidad (100% español)** | Clases grupales en vivo por Google Meet | Clases grupales en directo + grabaciones | Video pregrabado | **Video pregrabado de alta densidad + retos + Code Reviews 1:1 opcionales** |
| **Inversión estimada** | **\$675 – \$1.170 USD** (\$75–\$130/mes por 9 meses) | **~3.475 € – 6.950 €** (con o sin beca 50%) | **\$180 – \$240 USD/año** | **\$198 USD/año** (`DevTalles PRO`) + **299 €/año** (`Codely Pro`) + **\$0** (`JSCamp` + `Dalto`) |
| **Foco curricular** | Disperso (mete *WordPress* en Mód. 2 e *Intro a Python* en Mód. 3) | Bueno en Node/Colas e IA Guardrails, pero sin Docker, sin Tailwind, sin NestJS y con Next/Testing comprimidos | Fragmentado en JS/TS/React (rutas con 63,7% de horas de 2019–2022 y cursos clave huérfanos) | **100% alineado con ingeniería Full Stack TypeScript moderna de punta a punta** |
| **Decisión final acordada** | **Cancelar antes del Mes 2** (conservar base de Internet + Bash del Mes 1) | **Descartar espera e inscripción** (absorber sus mejores ideas en la Ruta Maestra) | **No suscribirse** (innecesario frente a DevTalles + Codely + JSCamp) | **Adoptar como plan maestro de 32 semanas (`4 h/día`)** |
