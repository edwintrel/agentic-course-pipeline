# Sesión 1: Conceptos Básicos y Taxonomía de Problemas de Optimización
*Fundamentos Matemáticos, Intuición Topológica y Modelado Canónico*

**Materia:** Técnicas de Optimización  
**Unidad 1:** Fundamentos de Optimización  
**Temas Cubiertos:**  
- 1.1 Conceptos básicos de optimización (variables, función objetivo, restricciones, óptimos locales vs. globales).  
- 1.2 Tipos de problemas de optimización (continuos, discretos, lineales, no lineales, convexos, no convexos).  
**Duración Estimada:** 120 minutos (2 horas pedagógicas)  
**Bibliografía Guía:** *Convex Optimization* (Boyd & Vandenberghe, Caps. 1 y 4); *Numerical Optimization* (Nocedal & Wright, Cap. 1).

---

## 1. Metadatos y Objetivos de Aprendizaje (Taxonomía de Bloom)

1. **Objetivo Conceptual (Comprender / Clasificar):**  
   Explicar con lenguaje intuitivo y modelar analíticamente un problema genérico de optimización $\min_{x \in \Omega} f(x)$, traduciendo las restricciones operativas y funciones de costo a su taxonomía formal (continuo/discreto, lineal/no lineal, convexo/no convexo).

2. **Objetivo Procedimental (Aplicar / Implementar):**  
   Construir e implementar en Python 3.10+ un laboratorio computacional reproducible que simule paisajes de costo convexos y no convexos (Rastrigin 2D), verificando numéricamente cómo los algoritmos de descenso local quedan atrapados en cráteres secundarios.

3. **Objetivo Crítico (Evaluar / Formular):**  
   Evaluar por qué la convexidad matemática garantiza certidumbre de optimalidad global, demostrando analíticamente el colapso de la búsqueda exhaustiva (Grid Search) ante la maldición de la dimensionalidad.

**Conexión Curricular:**  
Esta primera sesión edifica los cimientos intuitivos y axiomáticos de todo el curso. Prepara directamente la formulación de poliedros en Programación Lineal (Unidad 2), los algoritmos de Descenso por Gradiente y Cuasi-Newton (Unidad 3), la dominancia de Pareto (Unidad 4) y las metaheurísticas de escape estocástico (Unidad 5).

---

## 2. Núcleo Teórico (45 minutos)

---

### 2.1 El Dilema de la Optimización: Decisiones, Vallas y Objetivos

Imagina que estás diseñando una batería para un satélite de telecomunicaciones. Tienes que decidir:
- Cuántas celdas colocar, qué grosor darle al blindaje y qué voltaje de carga programar. Estas son tus **palancas de decisión**.

No puedes hacer lo que quieras:
- El satélite tiene un cohete que no despega si el peso excede los 45 kg, y la temperatura orbital no puede superar los 60 °C para no fundir los circuitos. Estas son tus **fronteras inflexibles**.

Y tienes un único deseo supremo:
- Quieres que la batería dure la mayor cantidad de años transmitiendo señal sin agotarse. Este es tu **objetivo**.

¿Cómo encuentras la combinación perfecta de perillas entre trillones de combinaciones posibles sin gastar miles de millones de dólares construyendo y probando satélites a ciegas?  
**Ese dilema universal es la optimización matemática.**

---

### 2.2 Modelos Mentales e Intuición Topológica: Tazas, Cordilleras e Islas

Para entender cómo operan las matemáticas de la optimización sin asustarte por los símbolos, visualicemos tres escenarios físicos:

1. **La Taza de Café (El Mundo Convexo):**  
   Imagina una taza de café perfectamente pulida con forma de tazón. Si colocas una canica en cualquier punto del borde y la sueltas con los ojos cerrados, la gravedad siempre, sin excepción, la hará rodar hasta el fondo exacto de la taza. No hay esquinas donde atorarse, no hay trampas. **El fondo es único y es accesible desde cualquier punto de partida.**

2. **La Cordillera Nublada con Cráteres (El Mundo No Convexo):**  
   Ahora imagina que estás caminando de noche en una cordillera montañosa con niebla espesa (visibilidad de 1 metro). Tu objetivo es encontrar el punto más bajo sobre el nivel del mar para encontrar agua. Como no ves el horizonte, tanteas con el pie y siempre das el paso en la dirección que desciende el suelo.  
   Eventualmente llegas al fondo de un pozo donde, mires hacia donde mires, el suelo sube. Te detienes creyendo que encontraste el punto más bajo. Sin embargo, estás en el fondo del cráter de un volcán a 2,500 metros de altitud (**mínimo local**). A 5 kilómetros de ti, oculto por la niebla y separado por una cresta empinada, se encuentra el verdadero valle del océano (**óptimo global**). La pendiente local te engañó.

3. **Las Islas Flotantes (El Mundo Discreto / Combinatorio):**  
   Imagina que el terreno no es continuo. Son rocas o islas numeradas en el aire. No puedes "deslizarte suavemente" ni sentir pendientes infinitesimales; estás en la isla 3 o estás en la isla 4. Para saber si la isla 49 es mejor que la 3, no hay sendero continuo: tienes que saltar a ciegas.

---

### 2.3 Formalización Matemática Canónica y Espacios de Búsqueda

Ahora que comprendemos la física del problema, démosle el lenguaje matemático universal que utilizan los científicos e ingenieros:

#### La Forma Canónica Estándar
Cualquier problema de decisión se formula matemáticamente como:

$$\begin{aligned}
\min_{x \in \mathbb{R}^n} \quad & f(x) \\
\text{sujeto a} \quad & g_i(x) \le 0, \quad i = 1, \dots, m \\
& h_j(x) = 0, \quad j = 1, \dots, p
\end{aligned}$$

Conectemos cada símbolo con nuestra analogía:
- **$x = (x_1, x_2, \dots, x_n)^T \in \mathbb{R}^n$ (Variables de Decisión):**  
  Son las coordenadas de tus pies en el mapa (el peso de la batería, el grosor del blindaje, el voltaje).
- **$f(x): \mathbb{R}^n \to \mathbb{R}$ (Función Objetivo):**  
  Es tu altímetro. Mide qué tan alto estás sobre el nivel del mar (el costo, el consumo energético, la tasa de error). Queremos que marque el menor valor posible.
  > *Nota de traducción:* Si querías maximizar algo (ej. ganancia o rendimiento $R(x)$), simplemente minimizas su negativo: $\max R(x) \iff \min -R(x)$.
- **$g_i(x) \le 0$ (Restricciones de Desigualdad):**  
  Son las vallas de seguridad y precipicios. Te dicen: "no pases de esta línea". Por ejemplo, $\text{peso} - 45 \le 0$.
- **$h_j(x) = 0$ (Restricciones de Igualdad):**  
  Son senderos obligatorios de los que no te puedes salir (leyes físicas de conservación de energía o masa).
- **$\Omega \subset \mathbb{R}^n$ (Espacio Factible):**  
  Es la zona segura delimitada por las vallas donde tus pies pueden pisar legalmente:
  $$\Omega = \{x \in \mathbb{R}^n \mid g_i(x) \le 0, \; h_j(x) = 0\}$$

#### Condiciones del Terreno: ¿Existe siempre una solución?
- **El Teorema de Weierstrass:** Si el terreno tiene una cerca perimetral finita (es **acotado**), incluye sus bordes (es **cerrado**) y la superficie no tiene agujeros negros infinitos (la función es **continua**), entonces la matemática garantiza con certeza absoluta que **existe al menos un punto más bajo (mínimo global)** en el mapa.

#### La Gran División: Convexidad vs. No Convexidad
- **¿Qué es un conjunto convexo?**  
  Si tomas dos puntos cualesquiera dentro del terreno y estiras una cuerda tensa entre ellos, toda la cuerda queda adentro del terreno.
- **¿Qué es una función convexa?**  
  Es la taza de café. Matemáticamente:
  $$f(\theta x + (1-\theta)y) \le \theta f(x) + (1-\theta)f(y), \quad \forall \theta \in [0, 1]$$
  *En palabras simples:* Si colocas una tirolesa tensa entre dos puntos de la montaña, la tirolesa siempre flotará por encima del suelo, nunca cortará la tierra.
- **El Teorema Dorado:** En una función convexa sobre un conjunto convexo, **cualquier mínimo local es obligatoriamente el mínimo global**.

---

### 2.4 Análisis de Puntos Críticos y Trampas Conceptuales Comunes

1. **Trampa de la Pendiente Cero (Punto de Silla):**  
   *La brecha común:* Muchos estudiantes creen que si el terreno es plano bajo sus pies ($\nabla f(x) = \mathbf{0}$), han llegado al fondo de un pozo.  
   *La realidad:* Imagina la silla de montar de un caballo. Si te paras en el centro exacto, está perfectamente plano ($\nabla f = 0$). Pero si caminas hacia la cabeza del caballo, el terreno sube; si das un paso hacia los costados (hacia los estribos), ¡el terreno cae abruptamente hacia abajo! La pendiente cero no distingue mínimos de máximos ni de puntos de silla. Solo la curvatura (los valores propios del Hessiano $\nabla^2 f$) revela la verdad.

2. **La Ilusión de la Computadora Infinita (Maldición de la Dimensionalidad):**  
   *La brecha común:* "¿Por qué preocuparnos por gradientes y fórmulas complejas si puedo hacer una cuadrícula de puntos en una computadora y evaluar todos?"  
   *La realidad:* Si tienes 1 variable y pruebas 100 valores, haces 100 pruebas. Si tienes 2 variables, haces $100 \times 100 = 10,000$. Pero si tienes 10 variables (un problema diminuto en ingeniería), necesitas $100^{10} = 10^{20}$ evaluaciones. A un millón de evaluaciones por segundo, tu computadora tardaría **más de 3.1 millones de años**. La búsqueda a ciegas colapsa en cuanto el problema se vuelve real.

3. **La Trampa de "Redondear la Solución Continua":**  
   *La brecha común:* Si necesitas decidir cuántos camiones despachar y la solución matemática con decimales te da 3.8 camiones, la intuición te dice que redondees a 4 camiones.  
   *La realidad:* Redondear puede hacer que la solución sea **infactible** (violar el presupuesto o exceder la capacidad) o que sea un desperdicio enorme frente al verdadero óptimo entero, que podría haber sido cambiar la ruta con 3 camiones más grandes.

---

### 2.5 Síntesis Conceptual y Reglas de Decisión

Para memorizar y explicar este tema a cualquier persona en 30 segundos:
- **Convexo:** *La Taza de Café.* Cualquier canica que sueltes llega al fondo global sin esfuerzo.
- **No Convexo:** *La Cordillera con Niebla.* El suelo desciende a pozos engañosos; necesitas buscar en varios lugares antes de confiar en una solución.
- **Discreto:** *Las Islas Flotantes.* No hay pendiente que valga; no puedes rodar, tienes que brincar.
- **La Regla de Oro:** *"En optimización, la frontera no está entre lo lineal y lo curvo, sino entre lo que tiene forma de taza (convexo) y lo que tiene forma de cordillera (no convexo)."*

---

## 3. Código para Google Colab (35 minutos)

El siguiente script en Python 3.10+ implementa y compara de forma visual y pedagógica la función continua multimodal de Rastrigin frente a un paisaje convexo parabólico puro, mostrando cómo un algoritmo a ciegas queda atrapado en pozos locales.

```python
# ==============================================================================
# TÉCNICAS DE OPTIMIZACIÓN - SESIÓN 1
# Tema: Visualización del Paisaje Convexo (Taza) vs No Convexo (Cordillera)
# Sintaxis: Python 3.10+ | Bibliotecas: NumPy, Matplotlib
# ==============================================================================

import numpy as np
import matplotlib.pyplot as plt
from matplotlib import cm

# Semilla fija para asegurar que todos los estudiantes obtengan idénticos resultados
np.random.seed(42)

# ------------------------------------------------------------------------------
# 1. Definición de Superficies de Costo: La Taza Convexa vs La Cordillera Multimodal
# ------------------------------------------------------------------------------
def paisaje_taza_convexa(x: np.ndarray, y: np.ndarray) -> np.ndarray:
    """Modela una taza de café perfecta: f(x, y) = x^2 + y^2."""
    return x**2 + y**2

def paisaje_cordillera_rastrigin(x: np.ndarray, y: np.ndarray, A: float = 10.0) -> np.ndarray:
    """
    Modela una cordillera con niebla: la base parabólica se deforma con oscilaciones.
    f(x, y) = 20 + (x^2 - 10*cos(2*pi*x)) + (y^2 - 10*cos(2*pi*y))
    """
    return 2 * A + (x**2 - A * np.cos(2 * np.pi * x)) + (y**2 - A * np.cos(2 * np.pi * y))

# ------------------------------------------------------------------------------
# 2. Generación del Espacio Continuo (Malla Cartesiana)
# ------------------------------------------------------------------------------
limite = 3.5
resolucion = 350
eje_x = np.linspace(-limite, limite, resolucion)
eje_y = np.linspace(-limite, limite, resolucion)
X, Y = np.meshgrid(eje_x, eje_y)

Z_taza = paisaje_taza_convexa(X, Y)
Z_cordillera = paisaje_cordillera_rastrigin(X, Y)

# ------------------------------------------------------------------------------
# 3. Simulación de Exploradores Ciegos (Muestreo Aleatorio en la Niebla)
# ------------------------------------------------------------------------------
n_exploradores = 50
exp_x = np.random.uniform(-limite, limite, n_exploradores)
exp_y = np.random.uniform(-limite, limite, n_exploradores)
exp_costos = paisaje_cordillera_rastrigin(exp_x, exp_y)

mejor_idx = np.argmin(exp_costos)
print("=== EXPEDICIÓN EN LA CORDILLERA NO CONVEXA ===")
print(f"Número de exploradores desplegados a ciegas: {n_exploradores}")
print(f"Mejor punto encontrado: ({exp_x[mejor_idx]:.3f}, {exp_y[mejor_idx]:.3f})")
print(f"Altitud alcanzada: {exp_costos[mejor_idx]:.3f}")
print(f"Altitud del valle real (Óptimo Global en 0,0): 0.000")
print(f"Distancia al éxito absoluto: {abs(exp_costos[mejor_idx] - 0.0):.3f} (Atrapado en cráter)\n")

# ------------------------------------------------------------------------------
# 4. Renderizado Pedagógico Comparativo (Dark Tech Aesthetics)
# ------------------------------------------------------------------------------
plt.style.use('dark_background')
fig = plt.figure(figsize=(16, 7), dpi=120)

# Panel 1: La Taza Convexa (Sin trampas)
ax1 = fig.add_subplot(1, 2, 1, projection='3d')
ax1.plot_surface(X, Y, Z_taza, cmap='cool', alpha=0.85, edgecolor='none')
ax1.scatter([0], [0], [0], color='#00F0FF', s=140, edgecolors='#ffffff', label='Fondo Único (0, 0)')
ax1.set_title("1. EL MUNDO CONVEXO: La Taza de Café\n(Cualquier canica rueda al fondo)", 
              color='#00F0FF', fontsize=11, fontweight='bold', pad=10)
ax1.set_xlabel("x1", color='#94a3b8')
ax1.set_ylabel("x2", color='#94a3b8')
ax1.set_zlabel("Costo f(x)", color='#94a3b8')
ax1.view_init(elev=30, azim=220)
ax1.legend(loc='upper right')

# Panel 2: La Cordillera No Convexa (Con cráteres y niebla)
ax2 = fig.add_subplot(1, 2, 2, projection='3d')
ax2.plot_surface(X, Y, Z_cordillera, cmap='magma', alpha=0.85, edgecolor='none')
ax2.scatter(exp_x, exp_y, exp_costos, color='#ff007f', s=30, alpha=0.8, label='Exploradores Atrapados')
ax2.scatter([exp_x[mejor_idx]], [exp_y[mejor_idx]], [exp_costos[mejor_idx]], 
            color='#ab26ff', s=160, marker='X', edgecolors='#ffffff', label='Mejor Hallazgo Local')
ax2.scatter([0], [0], [0], color='#00F0FF', s=180, marker='*', edgecolors='#ffffff', label='Valle Global (0, 0)')
ax2.set_title("2. EL MUNDO NO CONVEXO: La Cordillera con Niebla\n(Múltiples cráteres engañan a la pendiente)", 
              color='#ff007f', fontsize=11, fontweight='bold', pad=10)
ax2.set_xlabel("x1", color='#94a3b8')
ax2.set_ylabel("x2", color='#94a3b8')
ax2.set_zlabel("Costo f(x)", color='#94a3b8')
ax2.view_init(elev=35, azim=225)
ax2.legend(loc='upper right')

plt.tight_layout()
plt.show()
```

---

## 4. Evaluación Formativa (15 minutos)

### Pregunta 1
**Enunciado:** Considerando la analogía topológica de la taza de café (paisaje estrictamente convexo), ¿por qué cualquier método de descenso garantiza alcanzar el óptimo absoluto?
- **A)** Porque la taza de café no tiene paredes exteriores y las variables son infinitas.
- **B)** Porque al ser convexa, no existen cráteres secundarios donde la canica pueda frenarse; todo fondo local es forzosamente el fondo global.
- **C)** Porque las tazas de café eliminan las derivadas de segundo orden haciendo que el gradiente sea siempre constante.
- **D)** Porque las restricciones de igualdad son siempre cero en cualquier recipiente cerrado.

> **Respuesta Correcta:** **B**  
> **Justificación Detallada:**  
> - **A es Incorrecta:** La taza de café tiene límites y representa una función con cota inferior finita.  
> - **B es Correcta:** En un conjunto y función convexos, la curvatura siempre apunta hacia arriba ($\nabla^2 f \succeq 0$). No existen cuencas secundarias; cualquier paso que reduzca la función conduce al mínimo global.  
> - **C es Incorrecta:** Una taza de café parabólica clásica ($x^2 + y^2$) tiene segundas derivadas constantes y positivas ($\nabla^2 f = 2I$), no nulas.  
> - **D es Incorrecta:** La forma del recipiente describe la función objetivo y su convexidad, no impone restricciones de igualdad arbitrarias.

---

### Pregunta 2
**Enunciado:** Imagina que caminas sobre una silla de montar de un caballo y te detienes en el centro exacto donde el suelo está nivelado ($\nabla f = 0$). ¿Por qué este punto NO es un campamento seguro (mínimo local)?
- **A)** Porque la silla de montar no es continua y viola el teorema de Weierstrass.
- **B)** Porque aunque no hay pendiente, si te mueves hacia los lados (hacia los estribos) el terreno desciende; es un punto de silla con curvatura indefinida.
- **C)** Porque las sillas de montar son problemas puramente discretos que no admiten vectores en $\mathbb{R}^n$.
- **D)** Porque el costo en ese punto es forzosamente igual a $-\infty$.

> **Respuesta Correcta:** **B**  
> **Justificación Detallada:**  
> - **A es Incorrecta:** La superficie de una silla de montar ($z = x^2 - y^2$) es infinitamente suave y continua ($C^\infty$).  
> - **B es Correcta:** El gradiente nulo solo indica que el plano tangente es horizontal. En un punto de silla, una dirección tiene curvatura positiva (sube hacia la cabeza del caballo) y otra tiene curvatura negativa (cae hacia los costados), evidenciado por eigenvalores del Hessiano con signos mixtos.  
> - **C es Incorrecta:** Las variables espaciales de la superficie son continuas en $\mathbb{R}^2$.  
> - **D es Incorrecta:** El costo en $(0, 0)$ es exactamente cero, un valor finito.

---

### Pregunta 3
**Enunciado:** Si un estudiante afirma: *"Tengo una supercomputadora moderna; voy a dividir cada variable en 100 partes y probar todas las combinaciones posibles para encontrar el óptimo exacto de mi problema de 12 variables"*, ¿cuál es el error fatal en su razonamiento?
- **A)** Que las supercomputadoras no saben calcular funciones trigonométricas.
- **B)** Que la búsqueda en rejilla sufre la maldición de la dimensionalidad: probar $100^{12} = 10^{24}$ puntos requeriría millones de años.
- **C)** Que el teorema de Weierstrass prohíbe el uso de cuadrículas en espacios euclidianos.
- **D)** Que al dividir en 100 partes, el espacio de búsqueda se vuelve automáticamente infactible.

> **Respuesta Correcta:** **B**  
> **Justificación Detallada:**  
> - **A es Incorrecta:** Las computadoras evalúan funciones matemáticas en nanosegundos.  
> - **B es Correcta:** $100^{12} = 10^{24}$ operaciones. A $10^9$ evaluaciones por segundo, se requerirían $10^{15}$ segundos ($\approx 31.7$ millones de años). La búsqueda exhaustiva ingenua es computacionalmente inviable en problemas multivariables reales.  
> - **C es Incorrecta:** Weierstrass fundamenta la existencia de óptimos en conjuntos compactos, no restringe métodos de discretización.  
> - **D es Incorrecta:** La discretización no altera la factibilidad de los puntos muestreados.

---

### Pregunta 4
**Enunciado:** ¿Cuál es la diferencia intuitiva entre un problema determinista y uno estocástico en la toma de decisiones?
- **A)** En el determinista conocemos el mapa con precisión fotográfica; en el estocástico, el viento y la niebla cambian aleatoriamente la altura del terreno.
- **B)** El problema determinista solo admite números primos y el estocástico solo números pares.
- **C)** El problema determinista nunca tiene solución y el estocástico siempre tiene infinitas soluciones.
- **D)** El determinista usa derivadas parciales y el estocástico prohíbe el álgebra lineal.

> **Respuesta Correcta:** **A**  
> **Justificación Detallada:**  
> - **A es Correcta:** En modelos deterministas, todas las ecuaciones y parámetros son constantes exactas conocidas. En modelos estocásticos, las funciones de costo o restricciones contienen variables aleatorias (ej. demanda del mercado, clima, ruido térmico), por lo que se optimizan valores esperados o márgenes de riesgo.  
> - **B, C y D son Incorrectas:** Son aseveraciones absurdas sin ningún fundamento matemático.

---

### Pregunta 5
**Enunciado:** En la gestión de flotas de camiones de reparto, ¿por qué no podemos simplemente resolver el problema como si los camiones fueran números continuos (ej. despachar 2.7 camiones) y redondear al entero más cercano?
- **A)** Porque los camiones redondeados siempre explotan por sobrepresión mecánica.
- **B)** Porque redondear a 3 camiones puede violar la capacidad total de carga o dejar paquetes sin entregar, alejándonos del verdadero plan óptimo de transporte.
- **C)** Porque la programación lineal no permite escribir números decimales en su forma canónica.
- **D)** Porque el método Simplex solo funciona con números irracionales.

> **Respuesta Correcta:** **B**  
> **Justificación Detallada:**  
> - **A, C y D son Incorrectas:** Exageraciones o falacias conceptuales.  
> - **B es Correcta:** La heurística ingenua de redondear la solución continua relajada a menudo genera infactibilidad (viola restricciones de presupuesto o capacidad) o una solución enormemente subóptima. Se requieren métodos de optimización combinatoria exacta como *Branch and Bound*.

---

## 5. Reto Práctico (20 minutos)

### Enunciado del Reto: La Receta del Reactor de Polimerización
Imagina que eres el jefe de producción de una planta química. Debes ajustar dos perillas de una máquina:
- **Temperatura ($T$):** Entre 50 °C y 250 °C.
- **Presión ($P$):** Entre 1 bar y 20 bar.

La máquina produce un polímero especial con un porcentaje de rendimiento $R(T, P)$ modelado por dos campanas de calor combinadas:
$$R(T, P) = 100 \cdot \exp\left( -0.0005 (T - 160)^2 - 0.02 (P - 8)^2 \right) + 40 \cdot \exp\left( -0.001 (T - 80)^2 - 0.05 (P - 15)^2 \right) - 0.1 \cdot P$$

**Tus Fronteras de Seguridad (Las Vallas):**
1. $T + 10 P \le 320$ (Si superas este límite, las tuberías colapsan por fatiga térmica).
2. $P - 0.1 T \le 2$ (Si superas esta relación, el gas se condensa y daña la válvula).

**Misión:**
1. Escribe la función de costo que una computadora minimizaría (recuerda: maximizar rendimiento equivale a minimizar el rendimiento con signo negativo).
2. Programa un generador de 1,000 pruebas aleatorias, descarta aquellas que rompen las vallas de seguridad y encuentra los valores ideales de $T$ y $P$.

---

### Solucionario Docente Completo y Comentado

```python
# ==============================================================================
# SOLUCIONARIO DOCENTE: RETO PRÁCTICO - SESIÓN 1
# Optimización de Rendimiento en Reactor con Vallas de Seguridad Operativa
# ==============================================================================

import numpy as np
import matplotlib.pyplot as plt

np.random.seed(42)

# 1. Traducción del deseo a la función canónica: Minimizar f(T, P) = - R(T, P)
def costo_reactor(T: np.ndarray, P: np.ndarray) -> np.ndarray:
    rendimiento = (
        100.0 * np.exp(-0.0005 * (T - 160.0)**2 - 0.02 * (P - 8.0)**2) +
        40.0 * np.exp(-0.001 * (T - 80.0)**2 - 0.05 * (P - 15.0)**2) -
        0.1 * P
    )
    return -rendimiento  # Al minimizar el negativo, encontramos el punto más alto de rendimiento

# 2. Las Vallas de Seguridad (Condiciones Booleanas de Factibilidad)
def esta_dentro_de_la_zona_segura(T: np.ndarray, P: np.ndarray) -> np.ndarray:
    valla_temperatura_presion = (T + 10.0 * P) <= 320.0
    valla_prevencion_liquido = (P - 0.1 * T) <= 2.0
    return valla_temperatura_presion & valla_prevencion_liquido

# 3. Lanzamos 1,000 sondas exploratorias aleatorias en el espacio operativo
N_SONDAS = 1000
T_sondas = np.random.uniform(50.0, 250.0, N_SONDAS)
P_sondas = np.random.uniform(1.0, 20.0, N_SONDAS)

# Filtramos las sondas que no violaron ninguna valla
zona_segura = esta_dentro_de_la_zona_segura(T_sondas, P_sondas)
T_seguras = T_sondas[zona_segura]
P_seguras = P_sondas[zona_segura]

# Evaluamos el rendimiento de las sondas seguras
costos_seguros = costo_reactor(T_seguras, P_seguras)
rendimientos_seguros = -costos_seguros

mejor_idx = np.argmax(rendimientos_seguros)
mejor_T = T_seguras[mejor_idx]
mejor_P = P_seguras[mejor_idx]
mejor_R = rendimientos_seguros[mejor_idx]

print("=== REPORTE DOCENTE DE OPTIMIZACIÓN DEL REACTOR ===")
print(f"Total de combinaciones evaluadas: {N_SONDAS}")
print(f"Combinaciones seguras (Factibles en Omega): {len(T_seguras)} ({len(T_seguras)/N_SONDAS*100:.1f}%)")
print(f"Configuración Óptima Recomendada: Temperatura = {mejor_T:.1f} °C, Presión = {mejor_P:.1f} bar")
print(f"Rendimiento de Producción Alcanzado: {mejor_R:.2f}%\n")

# 4. Mapa Visual del Terreno y la Zona Segura
T_grid = np.linspace(50, 250, 300)
P_grid = np.linspace(1, 20, 300)
TG, PG = np.meshgrid(T_grid, P_grid)
RG = -costo_reactor(TG, PG)
ZonaG = esta_dentro_de_la_zona_segura(TG, PG)

plt.style.use('dark_background')
fig, ax = plt.subplots(figsize=(10, 6), dpi=120)

# Mapa de calor del rendimiento
cont = ax.contourf(TG, PG, RG, levels=30, cmap='inferno', alpha=0.65)
cbar = plt.colorbar(cont, ax=ax)
cbar.set_label("Rendimiento del Polímero (%)", color='#94a3b8')

# Sombreado de zona prohibida (fuera de las vallas)
ax.contourf(TG, PG, ~ZonaG, levels=[0.5, 1.0], colors=['#050811'], alpha=0.7)

# Trazado de las vallas de seguridad
ax.plot(T_grid, (320 - T_grid) / 10.0, color='#00F0FF', linestyle='--', linewidth=2, label='Valla 1: Límite Térmico-Mecánico')
ax.plot(T_grid, 0.1 * T_grid + 2.0, color='#ab26ff', linestyle='-.', linewidth=2, label='Valla 2: Límite de Condensación')

# Graficamos las sondas
ax.scatter(T_sondas[~zona_segura], P_sondas[~zona_segura], color='#ef4444', s=10, alpha=0.25, label='Sondas Peligrosas (Infactibles)')
ax.scatter(T_seguras, P_seguras, color='#10b981', s=15, alpha=0.5, label='Sondas en Zona Segura')
ax.scatter([mejor_T], [mejor_P], color='#00F0FF', s=190, marker='*', edgecolors='#ffffff', linewidth=1.5, 
           label=f'Ajuste Óptimo ({mejor_T:.1f}°C, {mejor_P:.1f} bar)')

ax.set_xlim(50, 250)
ax.set_ylim(1, 20)
ax.set_title("Mapa Operativo: El Terreno de Rendimiento y las Vallas de Seguridad", color='#00F0FF', fontsize=12, pad=12, fontweight='bold')
ax.set_xlabel("Temperatura de Operación T (°C)", color='#94a3b8')
ax.set_ylabel("Presión de Reacción P (bar)", color='#94a3b8')
ax.legend(loc='upper right', facecolor='#03050a', edgecolor='rgba(0, 240, 255, 0.3)', fontsize=8.5)
ax.grid(True, linestyle=':', alpha=0.25, color='#94a3b8')

plt.tight_layout()
plt.show()
```

---

## 6. Cierre y Reflexión Crítica (5 minutos)

<details>
<summary>1. ¿Cómo le explicarías a un estudiante de primer semestre por qué la convexidad es más importante que la linealidad?</summary>
<p>
Dile esto: "Una línea recta es muy fácil de entender, pero la mayoría de los fenómenos naturales son curvos (la gravedad, los costos marginales, la disipación de calor). La magia no está en exigir que el mundo sea recto, sino en verificar si tiene forma de taza de café. Si tiene forma de taza (es convexo), una computadora puede encontrar la mejor solución del universo en segundos. Pero si tiene forma de cordillera con cráteres (es no convexo), ni la supercomputadora más grande puede asegurarte que no estás atrapado en un pozo secundario."
</p>
</details>

<details>
<summary>2. ¿Por qué una persona en la niebla que solo mira sus propios pies no puede garantizar que está en el fondo del valle?</summary>
<p>
Porque la pendiente solo te da información local infinitesimal (el gradiente en un punto). Si estás en un cráter volcánico, el suelo sube a tu alrededor, dándote la falsa ilusión de que has llegado al punto más bajo de la Tierra. El gradiente es ciego a lo que está más allá de la colina inmediata.
</p>
</details>

<details>
<summary>3. ¿Qué ocurre con los cráteres cuando subimos a 1,000 dimensiones (como en una Red Neuronal)?</summary>
<p>
Para que un punto sea un cráter (mínimo local), el terreno tiene que subir en TODAS las 1,000 direcciones posibles simultáneamente. La probabilidad de que eso ocurra al azar es ínfima ($1/2^{1000}$). Por eso, en alta dimensión casi nunca nos atoramos en cráteres; nos encontramos con "lomos de caballo" gigantes (puntos de silla), de los cuales casi siempre hay una dirección para seguir bajando.
</p>
</details>

### Resumen Ejecutivo de la Sesión
- **La Esencia:** Optimizar es ajustar perillas ($x$) para minimizar una molestia o costo ($f(x)$) sin romper las vallas de seguridad ($\Omega$).
- **La Topología:** La convexidad es el santo grial porque garantiza que no hay valles engañosos (local = global).
- **El Peligro:** La búsqueda a ciegas (Grid Search) es una trampa mortal en alta dimensión por la maldición exponencial ($O(K^D)$).
- **El Mapa Mental:** Taza de café (convexo) vs. Cordillera nublada (no convexo) vs. Islas flotantes (discreto).
