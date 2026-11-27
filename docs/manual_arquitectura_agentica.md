# Manual Técnico de Arquitectura Agéntica: Pipeline Automatizado para Generación de Material Didáctico Interactivo

**Versión del Sistema:** 1.0 (Producción)  
**Entorno de Ejecución:** Google Antigravity (Agentic IDE)  
**Paradigma:** Arquitectura Modular Basada en Skills Desacopladas, Plantillas Inmutables y Ejecución Determinista en Dos Fases.

---

## 1. Planteamiento del Problema y Visión Arquitectónica

### 1.1 El Problema del *Prompting* Monolítico
Cuando se intenta automatizar la creación de materiales complejos (como un guion docente de 2 horas con código reproducible y una presentación web interactiva con simuladores y renderizado matemático) mediante un único prompt largo en un chat convencional, surgen cuatro fallos estructurales inevitables:

1. **Degradación de Atención (*Lost in the Middle*):** Al exigir simultáneamente rigor pedagógico, sintaxis de Python, fórmulas matemáticas en LaTeX, maquetación CSS/HTML y lógica de JavaScript en una sola pasada, el modelo omite detalles o recurre a comentarios de pereza (`// resto del código aquí`).
2. **Desperdicio Masivo de Tokens:** Regenerar miles de líneas de CSS y estructura HTML en cada clase consume una cantidad desproporcionada de tokens de salida y aumenta la probabilidad de romper el diseño visual.
3. **Pérdida de Estado entre Sesiones:** En un chat lineal, al cambiar de asignatura o avanzar entre sesiones, el contexto histórico se diluye o se contamina con materias anteriores.
4. **Fuga de Metadatos Metodológicos:** Cuando se instruye al modelo a usar un marco pedagógico (como la Técnica Feynman), tiende a exponer el andamiaje interno en los títulos visibles para el estudiante (ej. *"Paso 1 Feynman: Concepto"*).

### 1.2 La Solución: Ingeniería de Sistemas Agénticos en Antigravity
Para resolver estos cuellos de botella, el sistema se diseñó bajo una arquitectura de **Separación de Responsabilidades (*Separation of Concerns*)** ejecutada directamente sobre el sistema de archivos local (`fs`) mediante **Google Antigravity**.

El sistema sustituye el chat conversacional improvisado por:
* **Un Sistema de Archivos Estructurado** que actúa como base de datos persistente y memoria de estado.
* **Cuatro Skills Especializadas** con contratos estrictos de entrada y salida.
* **Una Plantilla HTML Inmutable (*Scaffold*)** y un **Manual de Estilo** que desacoplan el diseño visual de la generación de contenido.
* **Un Pipeline Determinista en Dos Fases** que garantiza que la presentación web nunca se construya hasta que el contenido académico haya sido redactado y validado en disco.

---

## 2. Topología del Sistema de Archivos (Estructura de Carpetas)

La raíz del proyecto (`workspace_clases/`) está diseñada para ser **agnóstica a la disciplina** (permite gestionar cursos de Inteligencia Artificial, Física, Matemáticas, Ingeniería de Software, etc., sin colisiones).

```text
📁 workspace_clases/
 │
 ├── 📄 .active_course                         # Archivo de estado volátil (puntero a la materia activa)
 ├── 📄 comandos.md                            # Documentación operativa rápida para el usuario
 ├── 📄 estilo.md                              # Design System inmutable y reglas pedagógicas globales
 │
 ├── 📁 templates/
 │    └── 🌐 slides_scaffold.html              # Molde HTML5/CSS3/JS puro con placeholders de inyección
 │
 ├── 📁 skills/                                # Cerebro modular del agente (instrucciones desacopladas)
 │    ├── 📁 course_manager/
 │    │    └── 📄 instructions.md            # Orquestador de comandos y gestor de estado
 │    ├── 📁 syllabus_curator/
 │    │    └── 📄 instructions.md            # Investigador bibliográfico e inicializador de cursos
 │    ├── 📁 lesson_designer/
 │    │    └── 📄 instructions.md            # Redactor del guion docente de 2 horas (Fase 1)
 │    └── 📁 darktech_slides_builder/
 │         └── 📄 instructions.md            # Compilador Front-End e inyector de slides (Fase 2)
 │
 └── 📁 drive_sync/                            # Directorio sincronizado con la nube (Google Drive)
      └── 📁 Material_Clases/
           └── 📁 [slug_materia]/            # Ej. fisica_computacional/ o aprendizaje_profundo/
                ├── 📄 temario_config.md       # Fuente de verdad curricular y bibliográfica del curso
                └── 📁 sesion_01_[tema_slug]/
                     ├── 📝 contenido_clase.md # Entregable Fase 1: Guion docente completo (2h)
                     └── 🌐 slides_darktech.html # Entregable Fase 2: Presentación web autocontenida
```

### Lógica de esta Estructura
* **Separación entre Motor y Datos:** Todo lo que reside en `skills/` y `templates/` constituye el **motor del sistema** (reutilizable e invariable). Todo lo que reside en `drive_sync/Material_Clases/` constituye los **datos generados** (crece dinámicamente con cada curso y sesión).
* **Persistencia Basada en Texto Plano (`.active_course`):** En lugar de depender de la memoria volátil de la ventana de chat, el agente escribe el identificador (`slug`) de la materia activa en un archivo oculto `.active_course`. Si cierras el IDE y lo abres semanas después, el sistema sabe exactamente en qué curso estabas trabajando.
* **Nomenclatura Normalizada (`snake_case`):** Todas las carpetas de materias y sesiones se transforman a minúsculas sin espacios ni caracteres especiales (`[slug_materia]`, `sesion_01_[tema_slug]`) para evitar errores de rutas en terminales Windows PowerShell, Linux o macOS.

---

## 3. Diagramas de Arquitectura y Flujo de Trabajo (Mermaid.js)

### 3.1 Arquitectura de Componentes e Interacción con el Disco

```mermaid
flowchart TD
    User([Usuario en IDE Antigravity]) -->|Escribe Comando| CM[Skill 1: course_manager]
    
    subgraph Estado [Gestión de Estado y Configuración]
        AC[(Archivo: .active_course)]
        EST[(estilo.md)]
        TPL[(templates/slides_scaffold.html)]
    end

    CM <-->|Lee / Actualiza| AC
    CM -->|NUEVA MATERIA| SC[Skill 2: syllabus_curator]
    CM -->|SESION N - Tema| LD[Skill 3: lesson_designer]

    subgraph Almacenamiento [drive_sync/Material_Clases/materia/]
        TC[(temario_config.md)]
        MD[(sesion_N/contenido_clase.md)]
        HTML[(sesion_N/slides_darktech.html)]
    end

    SC -->|Búsqueda Académica + 3 Libros| TC
    SC -->|Inicializa| AC

    TC -->|Contexto Curricular| LD
    EST -->|Reglas Feynman + Invisibilidad| LD
    LD -->|Fase 1: Escribe Guion 2h| MD

    MD -->|Input Validado| DSB[Skill 4: darktech_slides_builder]
    TPL -->|Molde Base CSS/JS| DSB
    EST -->|Reglas Dark Tech + KaTeX| DSB
    DSB -->|Fase 2: Inyecta y Compila| HTML
```

### 3.2 Diagrama de Secuencia: Ejecución Determinista de una Sesión (`SESION [N] - [Tema]`)

```mermaid
sequenceDiagram
    actor Docente
    participant IDE as Antigravity Engine
    participant CM as course_manager
    participant LD as lesson_designer
    participant DSB as darktech_slides_builder
    participant FS as Sistema de Archivos (Disco)

    Docente->>IDE: Ejecuta "SESION 02 - Redes Convolucionales"
    IDE->>CM: Enruta comando
    CM->>FS: Lee .active_course
    FS-->>CM: Retorna "aprendizaje_profundo"
    CM->>LD: Delega Fase 1 (Sesión 02, Tema)
    
    Note over LD,FS: FASE 1: Diseño Instruccional y Código
    LD->>FS: Lee temario_config.md y estilo.md
    LD->>LD: Aplica Técnica Feynman (Andamiaje invisible)
    LD->>LD: Genera código Python (seed=42) y Quiz crítico
    LD->>FS: Crea carpeta sesion_02_redes_convolucionales/
    LD->>FS: Escribe contenido_clase.md
    FS-->>LD: Confirmación de escritura OK
    
    LD->>DSB: Dispara Fase 2 automáticamente
    
    Note over DSB,FS: FASE 2: Compilación Web Front-End
    DSB->>FS: Lee contenido_clase.md y templates/slides_scaffold.html
    DSB->>DSB: Maqueta 18-22 slides (<div class="slide">)
    DSB->>DSB: Programa simulador Canvas + Vanilla JS
    DSB->>DSB: Sustituye {{CLASE_TITULO}} y {{SLIDES_HTML}}
    DSB->>FS: Escribe slides_darktech.html
    FS-->>DSB: Confirmación de escritura OK
    
    DSB-->>Docente: Reporta rutas finales listas para proyectar
```

---

## 4. Anatomía Detallada de los Componentes

Cada componente fue creado para aislar una preocupación específica del desarrollo de software y del diseño instruccional.

### 4.1 Los Archivos Fundacionales (Inmutables)

#### A. `estilo.md` (Constitución Visual y Pedagógica)
* **Por qué se creó:** Evitar la deriva estética y pedagógica entre sesiones. Si no existe un documento rector, cada clase generada tendría colores distintos, fuentes inconsistentes o explicaciones demasiado académicas.
* **Lógica interna:**
  * **Identidad Visual (*Dark Tech*):** Define paleta exacta (`#03050a` fondo, `#00F0FF` cian neón primario, `#ab26ff` púrpura eléctrico secundario), tarjetas con `backdrop-filter: blur(8px)`, tipografías (`Orbitron` para títulos técnicos, `Space Grotesk` para lectura) y bloqueo de relación de aspecto `16:9`.
  * **Motor Matemático (KaTeX):** Establece delimitadores estrictos (`$inline$` sin espacios internos y `$$display$$` dentro de contenedores dedicados) para renderizado instantáneo sin parpadeos.
  * **Resiliencia Offline y `@media print`:** Obliga a usar fuentes de respaldo del sistema y Vanilla JS puro (sin React, Vue ni librerías pesadas) para que el archivo `.html` funcione sin internet en cualquier aula y pueda exportarse a PDF limpio con `Ctrl + P`.
  * **Marco Pedagógico Feynman + Regla de Invisibilidad:** Define cómo estructurar las explicaciones complejas (Problema Real $\rightarrow$ Analogía Cotidiana $\rightarrow$ Formalización $\rightarrow$ Brechas Conceptuales), pero impone una restricción negativa crítica: **jamás mostrar las etiquetas metodológicas en los títulos visibles**.

#### B. `templates/slides_scaffold.html` (Plantilla Base de Inyección)
* **Por qué se creó:** Ahorrar hasta un 60% de tokens por sesión y eliminar errores de CSS/JavaScript en la navegación de diapositivas.
* **Lógica interna:**
  * Es un documento HTML5 completo y funcional que ya contiene todo el motor de presentación: el contenedor `.deck-viewport` en `16:9`, el deslizador `.slides-slider` con transiciones `cubic-bezier`, el controlador de teclado (`ArrowRight`, `ArrowLeft`, `Space`), soporte táctil (*swipe* para tabletas), estilos para acordeones interactivos (`<details>`/`<summary>`) y las reglas de salto de página `@media print`.
  * En el cuerpo principal contiene únicamente dos marcadores de posición (*placeholders*): `{{CLASE_TITULO}}` en la etiqueta `<title>` y `{{SLIDES_HTML}}` dentro del contenedor del slider. El agente solo debe reemplazar estas dos cadenas de texto.

---

### 4.2 Las Cuatro Skills Especializadas (`skills/`)

#### Skill 1: `course_manager` (`skills/course_manager/instructions.md`)
* **Propósito:** Actuar como *Router* y controlador de estado del espacio de trabajo. No redacta teoría ni escribe HTML.
* **Lógica:** Intercepta cualquier entrada del usuario, identifica qué comando se invocó, verifica si existe una materia activa leyendo `.active_course` y delega la ejecución a la skill correspondiente. También gestiona las políticas de sobrescritura para evitar carpetas duplicadas (`sesion_01_v2`, `sesion_01_copia`).

#### Skill 2: `syllabus_curator` (`skills/syllabus_curator/instructions.md`)
* **Propósito:** Inicializar asignaturas con rigor académico.
* **Lógica:** Cuando se da de alta una materia, esta skill recibe el temario crudo, busca y selecciona exactamente **3 libros académicos reales y contemporáneos**, mapea qué capítulos cubren cada unidad del temario y escribe el archivo maestro `temario_config.md`. Este archivo servirá de ancla bibliográfica para todas las sesiones futuras de ese curso.

#### Skill 3: `lesson_designer` (`skills/lesson_designer/instructions.md`)
* **Propósito:** Ejecutar la **Fase 1** de generación (Diseño Instruccional Profundo).
* **Lógica:** Lee `temario_config.md` y `estilo.md`, crea la subcarpeta de la sesión y redacta `contenido_clase.md` estructurado exactamente para una cátedra de **120 minutos (2 horas)**:
  1. **Objetivos Bloom (3 niveles):** Conceptual, procedimental y crítico.
  2. **Núcleo Teórico (45 min):** Analogías intuitivas, casos reales de industria y errores frecuentes.
  3. **Laboratorio Python para Colab (35 min):** Código reproducible con semillas fijas (`np.random.seed(42)`), generación de datos sintéticos, gráficas con Matplotlib/Seaborn y comentarios educativos línea por línea.
  4. **Evaluación Formativa (15 min):** 5 preguntas de opción múltiple enfocadas en análisis crítico, detallando por qué cada distractor es incorrecto.
  5. **Reto Práctico (20 min):** Problema aplicado para los alumnos + solucionario docente completo.
  6. **Cierre y Reflexión (5 min):** 3 preguntas detonadoras de pensamiento crítico.

#### Skill 4: `darktech_slides_builder` (`skills/darktech_slides_builder/instructions.md`)
* **Propósito:** Ejecutar la **Fase 2** de generación (Compilación Front-End Interactiva).
* **Lógica:** Toma como fuente exclusiva el archivo `contenido_clase.md` recién guardado en disco y lo transforma en una experiencia visual de **18 a 22 diapositivas** (`<div class="slide">...</div>`):
  * Sintetiza los bloques teóricos en tarjetas visuales asimétricas y ecuaciones KaTeX.
  * Programa desde cero un **simulador interactivo nativo** usando HTML5 `<canvas>` y Vanilla JS con *sliders* o botones funcionales para que el docente manipule parámetros en vivo durante la clase.
  * Maqueta el quiz y las preguntas de reflexión dentro de acordeones `<details><summary>` cerrados por defecto (revelando la respuesta con borde neón púrpura al hacer clic).
  * Inyecta todo el bloque HTML resultante dentro de `templates/slides_scaffold.html` y guarda el archivo final `slides_darktech.html`.

---

## 5. Catálogo Completo de Comandos del Sistema

El usuario opera toda la plataforma mediante 6 comandos deterministas en el chat del IDE:

| Comando | Parámetros | Skill Activada | Operaciones Internas y Efecto en Disco |
| :--- | :--- | :--- | :--- |
| **`NUEVA MATERIA`** | Ninguno (el agente solicita Nombre y Temario en el siguiente turno) | `course_manager` $\rightarrow$ `syllabus_curator` | 1. Crea `drive_sync/Material_Clases/[slug]/`.<br>2. Selecciona 3 libros de referencia y mapea capítulos.<br>3. Genera `temario_config.md`.<br>4. Actualiza `.active_course` con el nuevo `slug`. |
| **`CAMBIAR MATERIA`** | `[Nombre de la materia]` | `course_manager` | 1. Localiza el directorio correspondiente en `Material_Clases/`.<br>2. Lee `temario_config.md` para cargar el contexto.<br>3. Sobrescribe `.active_course`.<br>4. Muestra resumen de libros y sesiones existentes. |
| **`LISTAR MATERIAS`** | Ninguno | `course_manager` | 1. Escanea todos los subdirectorios en `drive_sync/Material_Clases/`.<br>2. Cuenta las carpetas `sesion_*` dentro de cada curso.<br>3. Imprime una tabla de auditoría en consola. |
| **`SESION`** | `[N] - [Tema específico]` | `course_manager` $\rightarrow$ `lesson_designer` $\rightarrow$ `darktech_slides_builder` | 1. Lee `.active_course` y `temario_config.md`.<br>2. Crea `sesion_[N]_[tema_slug]/`.<br>3. **Fase 1:** Genera `contenido_clase.md`.<br>4. **Fase 2:** Compila `slides_darktech.html` usando el scaffold. |
| **`REGENERAR SESION`** | `[N]` (opcional: instrucciones extra) | `course_manager` $\rightarrow$ `lesson_designer` $\rightarrow$ `darktech_slides_builder` | 1. Localiza la carpeta `sesion_[N]_*` existente.<br>2. Sobrescribe limpiamente `contenido_clase.md` y `slides_darktech.html` aplicando las reglas vigentes de `estilo.md` sin crear duplicados. |
| **`CORREGIR TITULOS SESION`** | `[N]` | `course_manager` $\rightarrow$ `lesson_designer` / `darktech_slides_builder` | 1. Audita `contenido_clase.md` y `slides_darktech.html` de la sesión indicada.<br>2. Purga cualquier meta-etiqueta metodológica visible (ej. *"Paso 1 Feynman"*).<br>3. Sustituye encabezados por títulos temáticos limpios sin alterar código ni simuladores. |

---

## 6. Ejecución Paso a Paso en Google Antigravity

Así es como el motor agéntico de Antigravity procesa internamente una instrucción desde que presionas `Enter` hasta que el archivo aparece en tu carpeta:

1. **Captura del Intent y Carga de Contexto:** Al escribir un comando en el panel de chat del IDE, Antigravity inspecciona la carpeta `skills/`. Identifica que `course_manager/instructions.md` es el punto de entrada encargado de interpretar la sintaxis del comando.
2. **Inspección del Sistema de Archivos (`fs`):** El agente ejecuta herramientas nativas de lectura de directorios (como `Get-ChildItem` en Windows o `ls` en Unix) para verificar la existencia de `.active_course` y validar la ruta de destino. *(Nota: En la primera ejecución, el IDE solicita permiso explícito al usuario para ejecutar comandos de lectura en disco).*
3. **Lectura de Restricciones Globales:** Antes de generar una sola palabra de contenido, el agente lee `estilo.md` y `temario_config.md` para cargar en su ventana de contexto la paleta de colores, el nivel académico del curso y las reglas de redacción.
4. **Ejecución Secuencial en Dos Fases (Checkpointing en Disco):**
   * *Fase 1:* El agente redacta `contenido_clase.md` y lo guarda físicamente en el disco duro. Al guardarlo, libera la presión de memoria sobre el contenido extenso de Python y la teoría detallada.
   * *Fase 2:* El agente abre `templates/slides_scaffold.html` en memoria, lee el `contenido_clase.md` recién guardado, construye las diapositivas y el código del simulador `<canvas>`, realiza la sustitución de cadenas sobre `{{SLIDES_HTML}}` y escribe `slides_darktech.html` en la misma carpeta.
5. **Sincronización Transparente:** Como la carpeta destino vive dentro de `drive_sync/`, el cliente de Google Drive detecta los nuevos archivos `.md` y `.html` y los sube automáticamente a la nube sin intervención manual.

---

## 7. Lecciones Aprendidas y Buenas Prácticas de Ingeniería Agéntica

Si deseas replicar esta arquitectura para construir otras herramientas automatizadas (generadores de software, pipelines de análisis de datos, redactores legales o sistemas de documentación técnica), aplica estos cinco principios fundamentales:

### 7.1 Desacopla el Contenedor del Contenido (*Scaffolding*)
Nunca pidas a un LLM que genere desde cero código estructural repetitivo (CSS, configuraciones de webpack, boilerplate HTML, encabezados corporativos). Crea una plantilla estática con marcadores claros (`{{PLACEHOLDER}}`) y haz que el agente inyecte únicamente la carga útil (*payload*). Esto reduce el consumo de tokens, acelera la respuesta y garantiza consistencia visual al 100%.

### 7.2 Implementa *Checkpointing* en Disco (Flujos Multifase)
Divide las tareas complejas en etapas secuenciales donde cada etapa escriba un archivo intermedio en el disco duro. El archivo generado en la Fase 1 (`contenido_clase.md`) actúa como un contrato estructurado y verificado que alimenta a la Fase 2 (`slides_darktech.html`). Si algo falla en la Fase 2, no tienes que volver a generar la Fase 1.

### 7.3 Usa el Sistema de Archivos como Memoria de Estado
No confíes en el historial del chat para mantener el estado de una aplicación. Utiliza archivos ligeros de configuración y punteros en texto plano (`.active_course`, `config.md`, `estado.json`). Esto hace que tu herramienta sea resiliente a reinicios del IDE y permite cambiar de contexto instantáneamente.

### 7.4 Blinda las Reglas Negativas (Invisibilidad Metodológica)
Los modelos de lenguaje tienden a verbalizar las instrucciones de sistema que reciben. Si le pides que *"use la técnica Feynman en 4 pasos"*, escribirá *"Paso 1 Feynman"* en el resultado final. Siempre que introduzcas un marco metodológico o estructural interno, acompaña la instrucción con una **regla negativa explícita** que prohíba imprimir el nombre de la metodología en los encabezados de salida.

### 7.5 Optimización y Economía de Tokens (Selección de Modelos)
En entornos agénticos modernos (como la familia Gemini 4 en Antigravity), asignar el modelo más pesado a todo el flujo es innecesario y costoso:
* **Modelos Ligeros/Rápidos (`Hydrogen` en nivel *Medium*):** Son el punto óptimo para pipelines bien estructurados con plantillas fijas. Manejan con soltura el enrutamiento de comandos, la redacción teórica y la inyección HTML consumiendo una fracción mínima de tokens.
* **Modelos Equilibrados o Pesados (`Neon` / `Argon` en nivel *Medium* o *High*):** Resérvalos exclusivamente para tareas puntuales de alta densidad lógica, como programar simuladores físicos complejos en `<canvas>` o depurar algoritmos matemáticos avanzados.
* **Evita los niveles *Extra High* en tareas rutinarias:** El costo en tokens de pensamiento previo (*reasoning tokens*) no se traduce en mejoras visibles cuando las reglas de salida ya están estrictamente acotadas por archivos de configuración.