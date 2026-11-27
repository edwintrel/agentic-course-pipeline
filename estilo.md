# Manual de Estilo y Especificaciones Visuales (estilo.md)

## 1. Identidad Visual (Dark Tech Core)
- Fondo base: `#03050a` con gradiente radial sutil a `#0a0f1d`.
- Acento primario (Cian Neón): `#00F0FF` (Títulos, estados activos, barras de progreso y cursores).
- Acento secundario (Púrpura Eléctrico): `#ab26ff` (Bordes interactivos, acentos y gradientes).
- Tarjetas y Contenedores: `rgba(10, 18, 36, 0.75)` con `backdrop-filter: blur(8px)` y borde `1px solid rgba(0, 240, 255, 0.25)`.
- Tipografías:
  - Primaria display: `'Orbitron'`, system-ui, sans-serif.
  - Texto de lectura y código: `'Space Grotesk'`, monospace, sans-serif.
- Proporción de aspecto: 16:9 bloqueado (`aspect-ratio: 16/9; max-width: 100vw; max-height: 100vh`).

---

## 2. Reglas de Renderizado Matemático (KaTeX)
- Motor: KaTeX vía CDN con fallback offline a texto formateado.
- Fórmulas en línea: Siempre `$expresión$` sin espacios tras los delimitadores (ej. `$f(x) = W^T x + b$`).
- Fórmulas en bloque: Siempre delimitadas por `$$ ... $$` y envueltas en `<div class="math-block">`.
- Matrices y vectores: Usar entornos estándar KaTeX (`\begin{pmatrix} ... \end{pmatrix}` o `\begin{bmatrix} ... \end{bmatrix}`).

---

## 3. Resiliencia y Modo Offline
- Ningún componente debe quedar inutilizable si falla la conexión a internet.
- Tipografías con fuentes de respaldo nativas del sistema (`monospace`, `sans-serif`).
- Scripts de navegación y simulación escritos exclusivamente en Vanilla JavaScript puro, sin frameworks pesados ni dependencias externas.

---

## 4. Modo Imprimible y Exportación a PDF (@media print)
- Todas las presentaciones deben incluir soporte directo para `Ctrl + P`.
- Al imprimir:
  - Desactivar transforms y sliders dinámicos (`transform: none !important`).
  - Cada diapositiva fuerza un salto de página (`page-break-after: always`).
  - Ocultar barras de controles flotantes (`display: none !important`).

---

## 5. Componentes Dinámicos Específicos
- Acordeones (`<details>` / `<summary>`):
  - Cerrados por defecto para quizzes y reflexiones.
  - Hover en `<summary>` con cursor pointer y transición a `#00F0FF`.
  - Contenedor abierto (`details[open]`) con borde neón púrpura `#ab26ff` y respuesta destacada.
- Simuladores embebidos:
  - Lienzo HTML5 Canvas con controles (sliders/botones) estilizados en cian.

  ---

## 6. Marco Pedagógico Obligatorio: Técnica Feynman
- **Principio Fundamental:** Explicar conceptos de alta complejidad matemática, física o algorítmica con lenguaje transparente, intuitivo y libre de jerga innecesaria.
- **Estructura de Explicación en 4 Pasos:**
  1. **El Problema Real:** Plantea el dilema que originó el concepto antes de mostrar cualquier fórmula o código.
  2. **Analogía Cotidiana / Intuitiva:** Traduce el mecanismo a un modelo mental accesible (mecánica cotidiana, escenarios tangibles) sin perder rigor formal.
  3. **Identificación de Brechas:** Desmonta los puntos ciegos o las trampas conceptuales donde los estudiantes suelen tropezar.
  4. **Simplificación y Síntesis:** Concluye con una regla mnemotécnica o resumen breve que un principiante pueda explicarle a otro.

- **Regla de Invisibilidad Metodológica (Crítico):**
  * La Técnica Feynman es un andamiaje interno de redacción, NUNCA contenido visible para el alumno.
  * Queda estrictamente PROHIBIDO incluir etiquetas o metadatos como "Paso 1 Feynman", "Paso 2 Feynman", "Analogía Feynman" o el nombre "Feynman" en títulos, subtítulos, diapositivas o encabezados de Markdown.
  * Los títulos de las diapositivas y secciones deben ser 100% temáticos, conceptuales y profesionales (ej. usar *"La Intuición Detrás del Gradiente"* o *"Mecánica de Optimización"*, NUNCA *"Paso 1 Feynman: Intuición"*).