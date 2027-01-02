# TASK.md — Asignación de Prácticas, Rúbricas y Evaluación (IA + Asesor Senior)

> **Propósito de este archivo:** Operacionalizar tus **horas de proyectos de software (`+6 a 10 h/semana`, adicionales y aparte de las `15 h/sem` Lun–Vie `7:00 pm – 10:00 pm` de visualización activa y ejercicios simultáneos en vivo)** mediante prácticas incrementales asignadas *just-in-time* conforme avanzas en cada curso. Cada práctica define requisitos concretos y una **rúbrica técnica compartida** para que tanto la **IA (Pre-revisión Tech Lead)** como tu **Asesor Senior** evalúen sobre exactamente los mismos estándares.
>
> - **Dónde guardar las entregas de prácticas de curso:** en `./practicas/<id>-<slug>/` (ver guía y plantilla de evaluación en [`./practicas/README.md`](./practicas/README.md)).
> - **Dónde guardar los 4 Proyectos Hito (Semanas 16, 29, 59 y 66):** en repositorios Git independientes dentro de `C:\Users\Madelein\Proyectos\` (ver [`./PROJECT.md`](./PROJECT.md) y [`./ARCHITECTURE.md`](./ARCHITECTURE.md)).

---

## 1. Ciclo de Vida y Flujo de Evaluación

```text
⬜ Pendiente → 🟡 En progreso → 🤖 Pre-revisión IA → 🧑‍💻 Revisión Senior (PR) → ✅ Aprobada
                                       ↑_________________________↓
                                         🔁 Cambios solicitados
```

1. **Rama propia por práctica:** crea una rama desde `main` (`git checkout -b practica/<id>-<slug>`) y trabaja dentro de `./practicas/<id>-<slug>/`.
2. **Pre-revisión obligatoria con IA antes del Senior:** pide a la IA una auditoría en **Rol B (Tech Lead)** sobre tu código para corregir fallos evidentes y documentarlos en `REVIEW.md` antes de invertir tiempo pago de tu asesor senior.
3. **Pull Request para el Asesor Senior:** sube tu rama a GitHub y abre un Pull Request contra `main` para recibir revisión línea por línea en condiciones reales de industria.
4. **Cierre y trazabilidad:** tras aprobar el PR y hacer merge, registra las conclusiones en `REVIEW.md`, actualiza puntos débiles en [`./STATE.md`](./STATE.md), mueve la tarea al historial de la Sección 4 y solicita la siguiente práctica.

---

## 2. Prácticas Activas (Bloque 1 — Curso `B1-C1`: HTML y CSS desde CERO)

### `T-B1-01` — Landing de Conferencia Técnica en HTML5 Semántico, Formularios Nativos, BEM y Flexbox

- **Curso vinculado:** `B1-C1` — *HTML y CSS desde CERO* (Soy Dalto, horas `06:00` a `12:30` aprox.)
- **Estado:** `⬜ Pendiente`
- **Carpeta de entrega:** `./practicas/b1-01-landing-conferencia/`
- **Rama Git sugerida:** `practica/b1-01-landing-conferencia`
- **Tecnologías permitidas:** Exclusivamente **HTML5 + CSS3 nativo** (**cero frameworks CSS y cero JavaScript**; el foco es dominar el núcleo del navegador).

#### Requisitos funcionales (sin copiar ningún diseño de video)
Construye desde cero la página web informativa y de registro para una **conferencia tecnológica ficticia inventada por ti** (ej. *DevSummit Caracas 2027* o el tema que elijas) que incluya:
1. **Cabecera y navegación fija/pegajosa (`position: sticky`):** marca/logo + mínimo 4 enlaces internos (`#ponentes`, `#agenda`, `#faq`, `#registro`) y un enlace destacado de acción (*CTA*).
2. **Sección Hero:** título principal único (`<h1>`), subtítulo, fecha/ubicación (`<time datetime="...">`), 2 acciones y al menos **2 iconos `<svg>` inline accesibles** *(para cubrir desde hoy la laguna de `<svg>` del curso)*.
3. **Tarjetas de Ponentes (Flexbox):** mínimo 3 ponentes en tarjetas (`<article>`) que se adapten de 1 columna en móvil a fila en escritorio usando **Flexbox** (`flex-wrap`, `gap`, `flex: 1 1 ...`), con imagen optimizada (`alt` descriptivo, `object-fit: cover`).
4. **Agenda del evento en tabla semántica:** tabla `<table>` con `<caption>`, `<thead>`, `<tbody>`, encabezados `<th scope="col">` / `<th scope="row">` y contenedor con desplazamiento seguro en pantallas angostas para evitar desbordamiento horizontal.
5. **Preguntas frecuentes nativas sin JS:** mínimo 4 preguntas implementadas con `<details>` y `<summary>` estilizados con transiciones o estados `:open` / `[open]`.
6. **Formulario de registro completo con validación HTML5 nativa:**
   - Agrupado con `<fieldset>` y `<legend>`.
   - Campos con `<label for="...">` explícitos: nombre completo (`required`, `minlength`), correo (`type="email"`, `required`), tipo de entrada (`<select>` con `<optgroup>` o grupo de `radio`), talleres de interés (`checkbox`), nivel de experiencia y aceptación de términos.
   - Estilos visuales diferenciados para `:focus-visible`, `:valid` / `:user-invalid` y botón `<button type="submit">`.
7. **Pie de página (`<footer>`):** enlaces secundarios, información de contacto con `<address>` y enlace *"Volver arriba"*.

#### Rúbrica de evaluación compartida (IA + Asesor Senior)
Cada criterio debe quedar en **Cumple** para aprobar el PR:

- [ ] **1. Semántica HTML5 real:** Uso correcto de `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<table>`, `<details>`, `<form>` y `<footer>`; jerarquía estricta de encabezados (`h1` único → `h2` → `h3`, sin saltos ni uso de `<h1>` solo por tamaño).
- [ ] **2. Accesibilidad comprobada:** Navegación 100% operable solo con teclado (`Tab`, `Shift+Tab`, `Enter`, `Space`) con foco visible (`:focus-visible`, nunca `outline: none` sin reemplazo); contraste legible; `alt` con significado; `<svg>` decorativos con `aria-hidden="true"`; **cero roles ARIA inventados o erróneos** (prohibido `role="slider"`).
- [ ] **3. Arquitectura CSS limpia:** `box-sizing: border-box` global, variables CSS (`:root`) para paleta, tipografía y espaciados, nomenclatura consistente (BEM u otra convención documentada), **cero estilos inline** y **cero `!important`**.
- [ ] **4. Responsive Mobile-First sin roturas:** Diseño verificado en `360px` (móvil), `768px` (tablet) y `1280px` (escritorio) con **cero scroll horizontal accidental** en `<body>`.
- [ ] **5. Calidad de ingeniería y entrega:** Código indentado y limpio, imágenes ligeras con rutas relativas, `README.md` explicando decisiones tomadas y cómo abrirlo, y archivo `REVIEW.md` creado (a partir de la plantilla de [`./practicas/README.md`](./practicas/README.md)).

---

## 3. Cola Próxima del Bloque 1 (Se detallan al aprobar la práctica anterior)

| ID | Título tentativo | Curso que la desbloquea | Carpeta prevista |
|---|---|---|---|
| `T-B1-02` | Layout Editorial + Dashboard Responsive con **CSS Grid, Subgrid, Container Queries y `clamp()`** | `B1-C1` (horas `14:00–24:01`) | `./practicas/b1-02-grid-dashboard/` |
| `T-B1-03` | Migración y Sistema de Diseño en **Tailwind CSS + Tema Claro/Oscuro accesible (`oklch`)** | `B1-C3`, `B1-C4`, `B1-C5`, `B1-C6` | `./practicas/b1-03-tailwind-theme/` |
| `T-B1-04` | Simulacro de **Git Profesional en Equipo** (ramas, conflicto real resuelto, `rebase`, `stash`, `revert` y PR) | `B1-C7` | `./practicas/b1-04-git-workflow/` |

*(Las prácticas del Bloque 2 se generarán al completar `T-B1-04` para mantener este archivo ligero y enfocado).*

---

## 4. Historial de Prácticas Completadas y Evaluadas

| ID | Práctica | Curso | Entrega | Pre-revisión IA | Revisión Senior | Fecha cierre |
|---|---|---|---|---|---|---|
| *(Aún sin prácticas cerradas)* | — | — | — | — | — | — |
