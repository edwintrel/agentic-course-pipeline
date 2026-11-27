# Configuración de Materia: Técnicas de Optimización

**Nombre Oficial:** TÉCNICAS DE OPTIMIZACIÓN  
**Slug:** `tecnicas_de_optimizacion`  
**Estado:** Activa  
**Ruta de Material:** `drive_sync/Material_Clases_IA/tecnicas_de_optimizacion/`

---

## 1. Temario Oficial y Estructura Curricular

### Unidad 1: Fundamentos de Optimización
- **1.1** Conceptos básicos de optimización (variables de decisión, espacio de búsqueda, óptimos locales vs. globales).
- **1.2** Tipos de problemas de optimización (continuos, discretos, lineales, no lineales, convexos, no convexos).
- **1.3** Funciones objetivo y restricciones (igualdad, desigualdad, factibilidad, penalizaciones).
- **1.4** Métodos de búsqueda exhaustiva y exploración de rejilla (grid search, random search analítico).

### Unidad 2: Optimización Lineal
- **2.1** Programación lineal (definición formal, formulación canónica y estándar).
- **2.2** Modelado de problemas de optimización lineal (asignación de recursos, transporte, mezclas).
- **2.3** Método Simplex (álgebra lineal subyacente, variables de holgura, pivoteo, método de dos fases).
- **2.4** Interpretación y análisis de resultados (dualidad, precios sombra, análisis de sensibilidad).

### Unidad 3: Métodos de Optimización No Lineal
- **3.1** Gradiente descendente (derivadas direccionales, tasa de aprendizaje, búsqueda de línea de Wolfe/Armijo, variantes estocásticas).
- **3.2** Métodos de Newton-Raphson (matriz Hessiana, aproximación cuadrática, convergencia cuadrática y limitaciones).
- **3.3** Métodos de Cuasi-Newton (aproximación del inverso del Hessiano, DFP, actualización BFGS y L-BFGS para alta dimensionalidad).
- **3.4** Optimización sin restricciones (condiciones de primer y segundo orden, estabilidad numérica).

### Unidad 4: Optimización Multiobjetivo
- **4.1** Definición de problemas de optimización multiobjetivo (conflicto de objetivos, espacio de objetivos vs. espacio de decisiones).
- **4.2** Métodos de agregación y ponderación (suma ponderada, método $\epsilon$-restricciones, limitaciones en frentes no convexos).
- **4.3** Métodos basados en dominancia (dominancia de Pareto, frentes de Pareto óptimos, clasificación no dominada).
- **4.4** Análisis de soluciones no dominadas (selección multicriterio a posteriori, métricas de hipervolumen y dispersión).

### Unidad 5: Optimización Heurística y Metaheurística
- **5.1** Algoritmos Genéticos (GA: codificación de cromosomas, selección por torneo/ruleta, cruce y mutación).
- **5.2** Búsqueda Tabú (TS: vecindarios, listas tabú, criterios de aspiración y diversificación).
- **5.3** Optimización por Colonia de Hormigas (ACO: feromonas artificiales, heurística de visibilidad, problemas de ruteo y permutación).
- **5.4** Algoritmos de Enjambre de Partículas (PSO: vectores de posición y velocidad, mejor histórico personal $p_{best}$, mejor global $g_{best}$, parámetros de inercia y aceleración).

---

## 2. Curaduría Bibliográfica Académica (3 Libros Oficiales)

### Libro 1: Teoría y Fundamentos de Convexidad y Modelado Analítico
- **Título:** *Convex Optimization*
- **Autores:** Stephen Boyd & Lieven Vandenberghe
- **Año:** 2004
- **Editorial:** Cambridge University Press
- **Cobertura Curricular:** Unidades 1, 2 y fundamentación de Unidad 3.
  - Capítulos 1–3: Conjuntos convexos, funciones convexas y operaciones que preservan convexidad.
  - Capítulo 4: Problemas de optimización convexa, programación lineal (LP), programación cuadrática (QP).
  - Capítulos 5 y 9: Dualidad de Lagrange, condiciones KKT y algoritmos de descenso sin restricciones.
- **Justificación Pedagógica:** Obra canónica fundamental a nivel mundial. Otorga al estudiante el rigor analítico indispensable para formalizar matemáticamente funciones objetivo, modelar restricciones y verificar la existencia de soluciones óptimas globales.

### Libro 2: Algoritmos Computacionales de Optimización Continua y No Lineal
- **Título:** *Numerical Optimization* (2nd Edition)
- **Autores:** Jorge Nocedal & Stephen J. Wright
- **Año:** 2006
- **Editorial:** Springer (Series in Operations Research and Financial Engineering)
- **Cobertura Curricular:** Unidades 2 y 3.
  - Capítulo 3: Métodos de búsqueda lineal (Line Search Methods) y condiciones de Wolfe.
  - Capítulo 6: Métodos de Cuasi-Newton (actualización BFGS, convergencia superlineal y L-BFGS).
  - Capítulo 13: Programación lineal y el algoritmo Simplex computacional.
- **Justificación Pedagógica:** Es el puente definitivo entre la derivación matemática y la implementación computacional en código (Python / SciPy / NumPy). Detalla el costo computacional de cálculo de gradientes y matrices hessianas, estabilidad numérica y escalamiento.

### Libro 3: Metaheurísticas, Métodos Poblacionales y Optimización Multiobjetivo
- **Título:** *Metaheuristics: From Design to Implementation*
- **Autores:** El-Ghazali Talbi
- **Año:** 2009
- **Editorial:** John Wiley & Sons
- **Cobertura Curricular:** Unidades 4 y 5.
  - Capítulo 2: Metaheurísticas de solución única y búsqueda local (Búsqueda Tabú, criterios de memoria y aspiración).
  - Capítulo 3: Metaheurísticas poblacionales (Algoritmos Genéticos, Enjambre de Partículas - PSO, Colonia de Hormigas - ACO).
  - Capítulo 4: Optimización multiobjetivo metaheurística (Concepto de Pareto, enfoques de agregación, algoritmos basados en dominancia y métricas de frentes de Pareto).
- **Justificación Pedagógica:** Proporciona un marco unificado moderno y riguroso para abordar problemas NP-completos, no diferenciables y con múltiples objetivos en conflicto, guiando tanto el diseño algorítmico como la evaluación experimental rigurosa.

---

## 3. Registro de Sesiones
*Las sesiones se generarán mediante el comando `SESION [N] - [Tema]`.*

| Sesión | Unidad | Tema Específico | Estado |
| :---: | :---: | :--- | :---: |
| 1 | Unidad 1 | 1.1 Conceptos básicos de optimización y 1.2 Tipos de problemas de optimización | Completada (.md y .html) |
| 2 | Unidad 1 | 1.3 Funciones objetivo y restricciones y 1.4 Métodos de búsqueda exhaustiva | Completada (.md y .html) |
| 3 | Unidad 2 | 2.1 Programación lineal (canónica y estándar) y 2.2 Modelado de problemas (recursos, transporte, mezclas) | Completada (.md y .html) |
| 4 | Unidad 2 | 2.3 Método Simplex y 2.4 Interpretación y análisis de resultados (dualidad y sensibilidad) | Completada (.md y .html) |
| 5 | Unidad 3 | 3.1 Gradiente descendente y 3.2 Métodos de Newton-Raphson | Completada (.md y .html) |
| 6 | Unidad 3 | 3.3 Métodos de Cuasi-Newton (BFGS y L-BFGS) y 3.4 Optimización sin restricciones | Completada (.md y .html) |
| 7 | Unidad 4 | 4.1 Definición de problemas multiobjetivo y 4.2 Métodos de agregación y ponderación (suma ponderada y ε-restricciones) | Completada (.md y .html) |
| 8 | Unidad 5 | 5.1 Algoritmos Genéticos (GA: codificación, selección, cruce y mutación) | Completada (.md y .html) |
| 9 | Unidad 4 | 4.3 Métodos basados en dominancia y 4.4 Análisis de soluciones no dominadas | Completada (.md y .html) |
| 10 | Unidad 5 | 5.2 Búsqueda Tabú (TS) y 5.3 Optimización por Colonia de Hormigas (ACO) | Completada (.md y .html) |
| 11 | Unidad 5 | 5.4 Algoritmos de Enjambre de Partículas (PSO: cinemática, inercia, constricción y topologías) | Completada (.md y .html) |
