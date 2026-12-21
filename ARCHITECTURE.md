# ARCHITECTURE.md — Arquitectura del Repositorio y Estrategia de Memoria

---

## 1. Propósito Arquitectónico

Este repositorio (`C:\Users\Madelein\Proyectos\ruta-maestra-fullstack`) aplica dos principios clave:
1. **Divulgación Progresiva (*Progressive Disclosure*):** separa el contexto fijo (*Nivel 0*), el estado operativo diario (*Nivel 1*: progreso, tareas y catálogo), las guías estructurales (*Nivel 2*) y la evidencia forense histórica (*Nivel 3*, inmutable), economizando ventana de contexto durante las 32 semanas.
2. **Única Fuente de Verdad (*Single Source of Truth*):** el avance real de cursos, marcas de tiempo y puntos débiles vive exclusivamente en [`./STATE.md`](./STATE.md), las prácticas activas y rúbricas viven en [`./TASK.md`](./TASK.md), y [`./RUTA_MAESTRA_FULLSTACK.md`](./RUTA_MAESTRA_FULLSTACK.md) permanece estable como catálogo maestro de temario y URLs exactas.

---

## 2. Árbol de Directorios y Función de Cada Fichero

```text
C:\Users\Madelein\Proyectos\
├── ruta-maestra-fullstack\                        # [ESTE REPOSITORIO] Centro de mando, memoria y dojo de prácticas
│   ├── .gitignore                                 # Excluye temporales de SO/editor, .env, node_modules, dist, .next, coverage
│   ├── GEMINI.md                                  # [Nivel 0] Contexto fijo + índice ligero de rutas bajo demanda
│   ├── STATE.md                                   # [Nivel 1] Única Fuente de Verdad: cursos, timestamps, suscripciones y puntos débiles
│   ├── TASK.md                                    # [Nivel 1] Prácticas activas (just-in-time), rúbricas compartidas e historial
│   ├── RUTA_MAESTRA_FULLSTACK.md                  # [Nivel 1] Catálogo maestro estable de 32 semanas con URLs verificadas
│   ├── RULES.md                                   # [Nivel 1] Reglas innegociables (100% video ES, anti-Legacy, código y estudio)
│   ├── AGENTS.md                                  # [Nivel 1] Protocolo de actuación IA (Tutor, Pre-revisor PR, Gestor STATE/TASK)
│   ├── PROJECT.md                                 # [Nivel 2] Objetivos detallados, decisiones estratégicas y specs de los 3 Hitos
│   ├── ARCHITECTURE.md                            # [Nivel 2] Este documento: mapa estructural, niveles de carga y flujo Git
│   ├── practicas\                                 # [Laboratorio evaluable] Entregas curso a curso para IA + Asesor Senior
│   │   ├── README.md                              # Convención de carpetas, flujo de Pull Requests y plantilla de REVIEW.md
│   │   └── b1-01-landing-conferencia\             # [Ejemplo activo] Código + README.md + REVIEW.md de cada práctica
│   └── artefactos\                                # [Nivel 3 - Carga solo bajo demanda] Respaldo verbatim inmutable
│       ├── 01_analisis_edteam_fullstack.md            # Auditoría completa del catálogo de EDteam (324 cursos, 43 rutas)
│       ├── 02_analisis_soydalto_fullstack.md          # Auditoría forense de la playlist de Soy Dalto (11 videos, 82h 48m)
│       ├── 03_ruta_maestra_fullstack_sesion_previa.md # Snapshot verbatim de la versión previa de la Ruta Maestra
│       ├── 04_auditoria_keepcoding_fullstack.md       # Artefacto separado: auditoría forense del PDF de KeepCoding (julio 2026)
│       └── 05_ruta_maestra_fullstack_final.md         # Snapshot verbatim del artefacto final de la Ruta Maestra
│
├── hito-1-ts-web-app\                             # [Futuro - Semana 8] Repositorio Git independiente para Entregable Hito 1
├── hito-2-nextjs-frontend-pro\                    # [Futuro - Semana 17] Repositorio Git independiente para Entregable Hito 2
└── hito-3-saas-fullstack-produccion\              # [Futuro - Semana 32] Repositorio Git independiente para Proyecto Estrella
```

> **Separación deliberada `./practicas/` vs. Repositorios de los 3 Hitos:**
> - Las **prácticas curso a curso** viven dentro de `./practicas/` para compartir **un solo repositorio en GitHub** con la IA y el asesor senior y revisar cada entrega vía Pull Request.
> - Los **3 Proyectos Hito de portafolio (Semanas 8, 17 y 32)** viven como **repositorios independientes hermanos** en `C:\Users\Madelein\Proyectos\` para mantener despliegues (Vercel/VPS), Docker Compose, GitHub Actions y tu portafolio público en GitHub completamente limpios y sin conflictos de repositorios anidados.

---

## 3. Jerarquía de Carga para Economizar Ventana de Contexto

```mermaid
flowchart TD
    L0["Nivel 0 (Siempre): GEMINI.md"] --> L1A["Nivel 1 (Sesion diaria): STATE.md + TASK.md"]
    L0 --> L1B["Nivel 1 (Catalogo / Reglas): RUTA_MAESTRA_FULLSTACK.md + RULES.md + AGENTS.md"]
    L0 --> L2["Nivel 2 (Practicas / Hitos / Mapa): practicas/README.md + PROJECT.md + ARCHITECTURE.md"]
    L0 -. "Solo si se consulta evidencia historica" .-> L3["Nivel 3 (Archivo inmutable): artefactos/01..05_*.md"]
```

- **Nivel 0 (`GEMINI.md`):** Se carga automáticamente al abrir este directorio como *Workspace*. Es casi estático y consume pocos tokens.
- **Nivel 1 (`STATE.md`, `TASK.md`, `RUTA_MAESTRA_FULLSTACK.md`, `RULES.md`, `AGENTS.md`):** Capa operativa diaria. En la mayoría de sesiones basta con leer `STATE.md` + `TASK.md` sin cargar el catálogo de 71 URLs ni las auditorías históricas.
- **Nivel 2 (`practicas/README.md`, `PROJECT.md`, `ARCHITECTURE.md`):** Guías de diseño, plantillas de evaluación y arquitectura de proyectos.
- **Nivel 3 (`artefactos/*.md`):** Archivos históricos inmutables (*read-only*). No deben editarse para conservar intacta la trazabilidad forense del 21/12/2026.

---

## 4. Flujo de Trabajo Recomendado con Git (Ramas y Pull Requests)

1. **Workspace activo:** Abre `C:\Users\Madelein\Proyectos\ruta-maestra-fullstack` como espacio de trabajo en Antigravity para consultar tu estado, recibir tutoría, entregar prácticas y actualizar tu seguimiento.
2. **Seguimiento continuo (`STATE.md`):** Al avanzar o cerrar un curso, actualiza [`./STATE.md`](./STATE.md) en `main` con commits convencionales (`docs(state): avanzar B1-C1 hasta hora 12:00`).
3. **Prácticas evaluables (`./practicas/` + PRs):**
   - Crea una rama por práctica (`git checkout -b practica/b1-01-landing-conferencia`).
   - Desarrolla en `./practicas/b1-01-landing-conferencia/` y solicita **Pre-revisión IA** (se registra en `REVIEW.md`).
   - Sube la rama a GitHub y abre un **Pull Request** para tu **Asesor Senior**.
   - Al aprobarse y fusionarse a `main`, registra las conclusiones en `REVIEW.md`, actualiza puntos débiles en `STATE.md` y cierra la tarea en `TASK.md`.
4. **Vinculación de Hitos:** Al crear los repositorios independientes de los Hitos 1, 2 y 3 en `C:\Users\Madelein\Proyectos\`, registra su ruta local y URL de GitHub/demo en [`./STATE.md`](./STATE.md).
