# ARCHITECTURE.md — Arquitectura del Repositorio y Estrategia de Memoria

---

## 1. Propósito Arquitectónico

Este repositorio (`C:\Users\Madelein\Proyectos\ruta-maestra-fullstack`) está diseñado con una arquitectura documental de **Divulgación Progresiva (*Progressive Disclosure*)**: separa el **estado vivo y accionable** (lectura rápida de pocos tokens) de la **evidencia forense histórica** (lectura bajo demanda), permitiendo que tanto el usuario como cualquier agente de IA mantengan contexto total durante las 32 semanas sin degradar ni saturar la ventana de contexto.

---

## 2. Árbol de Directorios y Función de Cada Fichero

```text
C:\Users\Madelein\Proyectos\
├── ruta-maestra-fullstack\                        # [ESTE REPOSITORIO] Centro de mando curricular y memoria
│   ├── .gitignore                                 # Exclusión de archivos temporales de SO, editores y entornos
│   ├── GEMINI.md                                  # [Nivel 0] Contexto ejecutivo + índice ligero de rutas bajo demanda
│   ├── RUTA_MAESTRA_FULLSTACK.md                  # [Nivel 1] Cronograma operativo de 32 semanas con checkboxes y URLs exactas
│   ├── RULES.md                                   # [Nivel 1] Reglas innegociables (100% video ES, anti-Legacy, código y estudio)
│   ├── AGENTS.md                                  # [Nivel 1] Protocolo de actuación para agentes IA (Tutor, Revisor PR, Progreso)
│   ├── PROJECT.md                                 # [Nivel 2] Objetivos detallados, síntesis de decisiones y specs de los 3 Hitos
│   ├── ARCHITECTURE.md                            # [Nivel 2] Este documento: mapa estructural, niveles de carga y flujo Git
│   └── artefactos\                                # [Nivel 3 - Carga solo bajo demanda] Respaldo verbatim de la sesión inicial
│       ├── 01_analisis_edteam_fullstack.md            # Auditoría completa del catálogo de EDteam (324 cursos, 43 rutas)
│       ├── 02_analisis_soydalto_fullstack.md          # Auditoría forense de la playlist de Soy Dalto (11 videos, 82h 48m)
│       ├── 03_ruta_maestra_fullstack_sesion_previa.md # Snapshot verbatim de la versión previa de la Ruta Maestra
│       ├── 04_auditoria_keepcoding_fullstack.md       # Artefacto separado: auditoría forense del PDF de KeepCoding (julio 2026)
│       └── 05_ruta_maestra_fullstack_final.md         # Snapshot verbatim del artefacto final de la Ruta Maestra
│
├── hito-1-ts-web-app\                             # [Futuro - Semana 8] Repositorio Git independiente para el Entregable Hito 1
├── hito-2-nextjs-frontend-pro\                    # [Futuro - Semana 17] Repositorio Git independiente para el Entregable Hito 2
└── hito-3-saas-fullstack-produccion\              # [Futuro - Semana 32] Repositorio Git independiente para el Proyecto Estrella
```

> **Por qué este repositorio vive en su propia subcarpeta dentro de `C:\Users\Madelein\Proyectos\`:**
> Mantener `ruta-maestra-fullstack` como un repositorio independiente evita colocar un `.git` en la carpeta raíz `Proyectos`, lo que impediría crear repositorios Git limpios y separados para cada práctica y para los **Hitos 1, 2 y 3** sin conflictos de repositorios anidados.

---

## 3. Jerarquía de Carga para Economizar Ventana de Contexto

```mermaid
flowchart TD
    L0["Nivel 0 (Siempre): GEMINI.md (~65 lineas)"] --> L1A["Nivel 1 (Estudio diario): RUTA_MAESTRA_FULLSTACK.md"]
    L0 --> L1B["Nivel 1 (Tutoria / Codigo): RULES.md + AGENTS.md"]
    L0 --> L2["Nivel 2 (Planificacion Hitos / Estructura): PROJECT.md + ARCHITECTURE.md"]
    L0 -. "Solo si se consulta evidencia historica" .-> L3["Nivel 3 (Archivo): artefactos/01..05_*.md"]
```

- **Nivel 0 (`GEMINI.md`):** Se carga automáticamente al abrir este directorio como *Workspace* en Antigravity o herramientas compatibles. Consume menos de 1.500 tokens y orienta al agente hacia la ruta exacta necesaria.
- **Nivel 1 (`RUTA_MAESTRA_FULLSTACK.md`, `RULES.md`, `AGENTS.md`):** Archivos operativos del día a día para abrir cursos, verificar reglas y marcar progreso semanal.
- **Nivel 2 (`PROJECT.md`, `ARCHITECTURE.md`):** Documentos de diseño macro para iniciar los Proyectos Hito o ampliar la estructura del repositorio (por ejemplo, si decides añadir una carpeta `notas/` con resúmenes propios por bloque).
- **Nivel 3 (`artefactos/*.md`):** Archivos históricos inmutables (*read-only*). No deben editarse para conservar intacta la trazabilidad forense de las investigaciones del 21/12/2026.

---

## 4. Flujo de Trabajo Recomendado con Git

1. **Workspace activo:** Abre `C:\Users\Madelein\Proyectos\ruta-maestra-fullstack` como espacio de trabajo cuando quieras consultar tu cronograma, pedir tutoría sobre un concepto o registrar tu avance semanal.
2. **Actualización semanal:** Al cerrar cada semana o curso en [`./RUTA_MAESTRA_FULLSTACK.md`](./RUTA_MAESTRA_FULLSTACK.md), cambia `- [ ]` por `- [x]`, actualiza tu punto actual en [`./GEMINI.md`](./GEMINI.md) y guarda el hito en el historial de Git (`git add -A` y `git commit -m "docs(progreso): completar semana X"`).
3. **Vinculación de Hitos:** Cuando crees los repositorios de código de los Hitos 1, 2 y 3 en `C:\Users\Madelein\Proyectos\`, añade la ruta local y la URL de GitHub de cada uno debajo del entregable correspondiente en `RUTA_MAESTRA_FULLSTACK.md`.
