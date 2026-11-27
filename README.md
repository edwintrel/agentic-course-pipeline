# Agentic Course Pipeline

[![Architecture](https://img.shields.io/badge/Architecture-Multi--Agent%20Skills-00F0FF?style=for-the-badge)](https://github.com/edwintrel/agentic-course-pipeline)
[![Runtime](https://img.shields.io/badge/Runtime-Google%20Antigravity%20IDE-ab26ff?style=for-the-badge)](https://github.com/edwintrel/agentic-course-pipeline)
[![Output](https://img.shields.io/badge/Output-Markdown%20%2B%20HTML5%20Canvas%20%2B%20KaTeX-0a0f1d?style=for-the-badge)](https://github.com/edwintrel/agentic-course-pipeline)

**`agentic-course-pipeline`** is an end-to-end, deterministic multi-agent orchestration system built to automate university-level instructional design, reproducible Python code lab generation, and interactive web slide deck compilation.

Engineered around a **decoupled Skill-based architecture**, this pipeline eliminates prompt bloat, prevents LLM context truncation, and enforces strict pedagogical and visual invariants across arbitrary STEM, data science, and engineering disciplines.

---

## The Problem It Solves

Creating high-rigor technical lectures (2-hour sessions) typically demands hours of fragmented manual effort: curating academic literature, structuring progressive intuitive explanations, writing and commenting reproducible lab scripts, designing conceptual quizzes, and coding interactive visual presentations.

Standard single-prompt LLM workflows fail at this scale due to:
1. **Token Exhaustion & Truncation:** Generating comprehensive lecture guides alongside raw HTML/CSS/JS in a single pass forces models to truncate code or degrade formatting.
2. **Design Drift:** Asking an LLM to write CSS from scratch on every run yields inconsistent layouts, broken math rendering, and non-printable decks.
3. **Pedagogical Leakage:** Unconstrained models often expose internal prompting frameworks (e.g., labeling sections *"Feynman Step 1"*) directly inside student-facing materials.

### The Solution
`agentic-course-pipeline` resolves these bottlenecks by separating **state routing**, **academic curation**, **instructional design**, and **front-end compilation** into four specialized, file-system-aware agent skills governed by immutable design contracts.

---

## System Architecture & Workflow

The pipeline operates as a deterministic state machine over a local/cloud-synced workspace (`workspace_clases`), enforcing a strict **Two-Phase Generation Protocol**:

```mermaid
flowchart TD
    User([User Command]) --> Router[Skill 1: Course Manager]
    
    Router -->|NUEVA MATERIA| Curator[Skill 2: Syllabus Curator]
    Curator --> Config[(temario_config.md)]
    
    Router -->|SESION N - Tema| Phase1[Phase 1: Lesson Designer]
    Config -.->|Context Injection| Phase1
    Phase1 --> LessonMD[(contenido_clase.md)]
    
    LessonMD -->|Deterministic Trigger| Phase2[Phase 2: DarkTech Slides Builder]
    Style[(estilo.md)] -.->|Design Invariants| Phase2
    Scaffold[(slides_scaffold.html)] -.->|Immutable Template| Phase2
    
    Phase2 --> FinalHTML[(slides_darktech.html)]