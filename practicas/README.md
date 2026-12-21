# `./practicas/` — Laboratorio de Prácticas Evaluables (IA + Asesor Senior)

Este directorio aloja todas las **prácticas progresivas y mini-proyectos de cada curso** asignados en [`../TASK.md`](../TASK.md). Funciona como tu entorno de entrenamiento versionado para que tanto los agentes de IA como tu asesor senior puedan auditar tu evolución técnica desde un único repositorio.

> [!IMPORTANT]
> **Qué va aquí vs. qué va en un repositorio independiente:**
> - **Aquí (`./practicas/`):** ejercicios guiados, katas, maquetaciones, retos de JS/TS, mini-apps de React/SQL/NestJS y prácticas asignadas por curso (`T-B1-01`, `T-B2-01`, etc.).
> - **Fuera de aquí (repositorios hermanos en `C:\Users\Madelein\Proyectos\`):** los **3 Proyectos Hito de Portafolio** (`hito-1-...`, `hito-2-...`, `hito-3-...`), para mantener su despliegue, CI/CD y presentación pública en GitHub completamente limpios e independientes.

---

## 1. Convención de Nombres y Estructura de Cada Entrega

Cada práctica vive en su propia subcarpeta con el formato `b<bloque>-<numero>-<slug-descriptivo>`:

```text
practicas/
├── README.md                              # Esta guía y plantilla de REVIEW.md
└── b1-01-landing-conferencia/             # Ejemplo de entrega
    ├── README.md                          # Cómo ejecutarlo, decisiones de diseño y dudas para el revisor
    ├── REVIEW.md                          # Evaluación estructurada (Pre-revisión IA + Notas Asesor Senior)
    ├── index.html
    ├── css/
    │   └── styles.css
    └── assets/
```

**Reglas de higiene del repositorio:**
- Nunca subas `node_modules/`, `dist/`, `.next/`, `coverage/` ni archivos `.env` con secretos (ya están bloqueados por [`../.gitignore`](../.gitignore)).
- Incluye siempre un `README.md` breve dentro de la práctica con los pasos exactos para abrirla o ejecutarla (p. ej. *abrir `index.html` con Live Server* o `npm install && npm run dev`).

---

## 2. Flujo Profesional de Entrega y Revisión (Pull Requests)

1. **Crear rama desde `main`:**
   ```powershell
   git checkout main
   git checkout -b practica/b1-01-landing-conferencia
   ```
2. **Construir sin *vibe coding*:** desarrolla el 100% de la solución dentro de `./practicas/b1-01-landing-conferencia/` cumpliendo la rúbrica de [`../TASK.md`](../TASK.md) y [`../RULES.md`](../RULES.md).
3. **Pre-revisión IA (Filtro de calidad previo):**
   - Pide al agente IA una revisión en **Rol B (Tech Lead)** sobre tu carpeta de práctica.
   - Corrige los bloqueantes señalados y guarda el dictamen final de la IA en `./practicas/<carpeta>/REVIEW.md`.
4. **Revisión del Asesor Senior vía Pull Request:**
   - Sube tu rama a GitHub (`git push -u origin practica/b1-01-landing-conferencia`) y abre un **Pull Request hacia `main`** pegando la rúbrica de `TASK.md` en la descripción del PR.
   - Comparte la URL del PR con tu asesor senior para que comente directamente sobre las líneas de código.
5. **Merge y actualización de memoria:**
   - Una vez aprobado el PR y fusionado en `main`, pega las conclusiones del asesor en `REVIEW.md`, registra cualquier punto débil recurrente en [`../STATE.md`](../STATE.md) y marca la práctica como `✅ Aprobada` en [`../TASK.md`](../TASK.md).

---

## 3. Plantilla de `REVIEW.md` (copiar dentro de cada práctica)

```markdown
# REVIEW — <ID y Nombre de la Práctica>

- **Práctica:** `T-BX-XX`
- **Rama / Pull Request:** `practica/...` · *(Enlace al PR en GitHub)*
- **Fecha de entrega:** `AAAA-MM-DD`

---

## 1. Pre-revisión IA (Tech Lead)

- **Fecha:** `AAAA-MM-DD`
- **Veredicto:** `Aprobada para PR Senior` | `Requiere correcciones previas`

### Checklist contra rúbrica (`TASK.md`)
- [ ] Criterio 1
- [ ] Criterio 2
- [ ] Criterio 3

### Bloqueantes detectados (obligatorio corregir antes del Senior)
1. ...

### Mejoras recomendadas (no bloqueantes)
1. ...

### Preguntas de defensa técnica (simulacro entrevista)
1. ...

---

## 2. Evaluación del Asesor Senior

- **Fecha:** `AAAA-MM-DD`
- **Veredicto:** `Aprobada` | `Cambios solicitados`

### Hallazgos clave y feedback del Senior
- ...

### Acciones / Puntos débiles trasladados a `STATE.md`
- ...
```
