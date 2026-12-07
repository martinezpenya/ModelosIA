---
marp: true
---
<!--
theme: gaia
size: 16:9
_class: lead
paginate: true
marp: false
backgroundColor: #000
backgroundImage: url('img/hero-backgroundIES.jpg')
-->
<style>
section::after {
  content: attr(data-marpit-pagination) '/' attr(data-marpit-pagination-total);}
img[alt~="center"] {
  display: block;
  margin: 0 auto;
}
table {
  margin-left: auto;
  margin-right: auto;
}
footer {
  font-size: 20px;
 }
header {
  font-size: 16px;
 }
</style>
<style scoped>
section {
  @extend .markdown-body;
  font-size: 28px;
  justify-content: top;
 }
</style>

![h:260 center](../assets/cover.png)
# UD02: Modelos de IA y resolución de problemas
#### Modelos de Inteligencia Artificial
###### version: 2026-12-07

---
<!-- footer: d.martinezpena@edu.gva.es -->
<!-- header: Modelos de Inteligencia Artificial 26-27 (UD02_1)-->
<style scoped>section { font-size: 28px; }</style>

<!-- Cada bloque de este índice se corresponde con un criterio de RA2: bloque 1 con RA2-a, bloque 2 con RA2-b, bloque 3 con RA2-c, bloque 4 con RA2-d, bloque 5 con RA2-e y bloque 6 con RA2-f. -->

# ¿Qué veremos?
1. Sistema de resolución de problemas y búsqueda
2. Clasificación de modelos de IA
3. Automatización de tareas
4. Razonamiento impreciso: lógica difusa
5. Sistemas basados en reglas
6. Adecuación del modelo, y Robocode como caso completo

---

## RA2 y sus criterios de evaluación
<!-- (§2 de los apuntes) -->

**RA2**: implementa sistemas de resolución de problemas con modelos de IA.

| CE | Criterio |
|---|---|
| a | Requisitos de un SRP |
| b, c | Clasificación de modelos de IA y automatización de tareas |
| d, e | Razonamiento impreciso y sistemas basados en reglas |
| f | Adecuación del modelo |

---

## Hilo conductor de la unidad

<!-- La unidad son 12 horas repartidas entre las semanas 7 y 10 del curso, del 9 de noviembre al 3 de diciembre. (§3 de los apuntes) -->

**Antes de programar IA hay que saber formalizar un problema y elegir bien el modelo.**

Modelar → clasificar → automatizar → razonar (difuso y por reglas) → decidir → implementar.

El cierre de la unidad, Robocode, recorre las seis fases con un bot de combate real.

---
<!-- _class: lead -->
# 1. Sistema de resolución de problemas (RA2-a)

---

## Cinco requisitos de un SRP

<!-- Los cinco requisitos no son independientes entre sí: un sistema puede cumplir muy bien cuatro y fallar por el quinto, como un algoritmo de búsqueda óptimo que nadie sabe usar porque no tiene una interfaz comprensible. -->

1. **Representación**: elegir estructura y modelo fieles al problema.
2. **Razonamiento y decisión**: lógica, aprendizaje o búsqueda heurística.
3. **Aprendizaje y adaptabilidad**: mejorar con la experiencia.
4. **Eficiencia computacional**: respuestas rápidas y escalables.
5. **Interacción con las personas usuarias**: interfaz comprensible.

---

## El espacio de estados

<!-- AIMA es «Artificial Intelligence: A Modern Approach», el manual de referencia de Stuart Russell y Peter Norvig que fija estos cinco elementos formales de un sistema de resolución de problemas. (§4.2 de los apuntes) -->

```mermaid
flowchart LR
    S0[Estado inicial] --> A1[Acción] --> S1[Estado 1] --> SOBJ[Estado objetivo]
    S0 --> A2[Acción] --> S2[Estado 2] --> SOBJ
```

Un problema bien planteado responde a: ¿estado inicial?, ¿acciones aplicables?, ¿modelo de transición?, ¿test de objetivo?, ¿coste de camino?

---

## Jarras 8-5-3

<!-- Acciones: llenar una jarra hasta el tope, vaciarla por completo, o verter de una en otra hasta que la que recibe se llene o la que vierte se vacíe. El espacio de estados es pequeño: como mucho (8+1)×(5+1)×(3+1) combinaciones. (§4.3.1 de los apuntes) -->

Medir una cantidad exacta con jarras sin marcas: llenar, vaciar o verter entre jarras.

Estado `[jarra8, jarra5, jarra3]`: de `[8,0,0]` a `[4,4,0]` en 7 pasos.

**Interesa el camino más corto** (menos trasvases) → encaja con **BFS**.

---

## Misioneros y caníbales

<!-- Movimientos posibles con 1 o 2 personas en la barca; se descarta cualquier estado donde los caníbales superen a los misioneros en una orilla con misioneros presentes. Solución óptima: 11 cruces. (§4.3.2 de los apuntes) -->

3 misioneros y 3 caníbales cruzan un río en una barca de 1-2 plazas, sin que los caníbales superen nunca a los misioneros en ninguna orilla.

Estado `⟨m,c,barca⟩`: de `⟨3,3,1⟩` a `⟨0,0,0⟩`.

**Hay estados prohibidos que podar** → backtracking (DFS), o BFS si importa el número de cruces.

---

## 8-reinas

<!-- Sin restricciones (cualquier casilla de las 64), hay 4.426.165.368 arreglos posibles; exigir una reina por columna lo reduce a 8!=40.320 permutaciones; de esas, solo 92 cumplen también filas y diagonales. (§4.3.3 de los apuntes) -->

Colocar 8 reinas en un tablero 8×8 sin que ninguna ataque a otra (fila, columna, diagonal).

Representación: una columna por reina → 40.320 permutaciones, **92 soluciones**.

**No hay camino más corto que buscar**: es satisfacción de restricciones (CSP) → **backtracking**.

---

## 15-puzzle

<!-- 16!/2 porque solo la mitad de las permutaciones son alcanzables moviendo fichas; las soluciones óptimas pueden necesitar hasta 80 movimientos. (§4.3.4 de los apuntes) -->

Mover fichas en una matriz 4×4 hasta el orden objetivo.

≈10,46·10¹² estados: BFS y DFS son **inviables** por tamaño.

**Aquí la heurística no es opcional**: A\* con Manhattan distance es la única opción realista.

---

## ¿Qué algoritmo para qué problema?

| Problema | Qué busca | Algoritmo |
|---|---|---|
| Jarras | Camino más corto | **BFS** |
| Misioneros y caníbales | Camino sin estados prohibidos | **BFS / DFS con poda** |
| 8-reinas | Una solución válida (CSP) | **Backtracking (DFS)** |
| 15-puzzle | Camino óptimo en espacio enorme | **A\* con heurística** |

---

## La explosión combinatoria

El número de estados crece **exponencialmente** con el tamaño del problema (factor de ramificación `b` elevado a profundidad `d`).

Un espacio real (rutas de reparto, planificación) es enorme: hace falta una estrategia de búsqueda y, cuando se puede, una heurística.

---

## BFS, DFS y A*

<!-- BFS son las siglas de breadth-first search (búsqueda en anchura) y DFS las de depth-first search (búsqueda en profundidad). En memoria, BFS y A* son O(b elevado a d) en el peor caso porque guardan todos los estados de un nivel; DFS es mucho más ligera, O(b por d), porque solo mantiene el camino actual. (§4.4 de los apuntes) -->

| Criterio | BFS | DFS | A* |
|---|---|---|---|
| Estructura | Cola (FIFO) | Pila (LIFO) | Cola de prioridad `f=g+h` |
| Completa | Sí | No | Sí |
| Óptima | Sí (coste unitario) | No | Sí (heurística admisible) |
| Cuándo usar | Camino más corto en pasos | Exploración exhaustiva | Ruta óptima con costes variados |

---

## BFS: cómo funciona

<!-- Explora por niveles: primero todos los estados a 1 acción del inicio, luego a 2 acciones, etc. Por eso garantiza el camino más corto en pasos, pero guarda en memoria todos los estados del nivel actual. Traza sobre las jarras: nivel 0 [8,0,0] → nivel 1 [3,5,0], [8,0,3], [5,0,3]... → nivel 2 → ... hasta [4,4,0]. (§4.4.1 de los apuntes) -->

Explora el espacio de estados **por niveles**, nivel a nivel completo, usando una cola FIFO.

**Pros**: encuentra siempre el camino más corto en número de pasos; es completa.
**Contras**: guarda en memoria todos los estados del nivel actual — puede agotar la memoria en espacios grandes.

---

## DFS y backtracking: cómo funciona

<!-- DFS baja hasta el fondo de una rama antes de probar otra: usa poca memoria (solo el camino actual) pero puede no ser óptima. El backtracking descarta un estado inválido sin expandirlo y retrocede al último punto con alternativas. Traza sobre las 8-reinas: columna 1 fila 1 (válido) → columna 2 fila 1 (inválido), fila 2 (inválido), fila 3 (válido) → columna 3 sin fila válida → retrocede a columna 2 y prueba otra fila. (§4.4.2 de los apuntes) -->

Baja hasta el fondo de una rama antes de probar otra, usando una pila (o recursión).

**Pros**: usa muy poca memoria (solo el camino actual); el **backtracking** descarta de inmediato una rama inválida y retrocede, sin explorarla entera.
**Contras**: no garantiza la solución óptima; puede no terminar en espacios infinitos sin control.

---

## A*: cómo funciona

<!-- f(n) = g(n) + h(n): coste acumulado más una estimación admisible de lo que falta. Expande siempre el estado con menor f de la frontera, no el más reciente ni el más antiguo, por eso ignora ramas que se alejan del objetivo aunque BFS las exploraría igual. Heurísticas admisibles habituales en rejillas: número de fichas mal colocadas, o distancia de Manhattan. Regla práctica (Red Blob Games): usa el algoritmo más simple que puedas — BFS si todos los costes son iguales, A* con la heurística más simple si buscas un único objetivo. (§4.4.3 de los apuntes) -->

Combina el coste ya recorrido `g(n)` con una **heurística** `h(n)` que estima lo que falta (`f(n) = g(n) + h(n)`) y expande siempre el estado de menor `f`.

**Pros**: completo y óptimo con una heurística admisible; evita explorar ramas que se alejan del objetivo.
**Contras**: necesita diseñar una buena heurística; sin ella, degenera en un BFS más costoso.

---
<!-- _class: lead -->
# 2. Clasificación de modelos de IA (RA2-b)

---

## Por paradigma de aprendizaje
<style scoped>section { font-size: 20px; }</style>

<!-- En scikit-learn, el supervisado se implementa con regresión logística, SVM o árboles; el no supervisado con k-means, DBSCAN o PCA; el de refuerzo queda fuera del stack estándar del curso. (§5.1 de los apuntes) -->

| | Supervisado | No supervisado | Refuerzo |
|---|---|---|---|
| Datos | Etiquetados | Sin etiquetas | Recompensas |
| Objetivo | Predecir la salida | Descubrir patrones | Maximizar recompensa |
| Tareas | Clasificación, regresión | Clustering, detección de anomalías, reducción de dim. | Control, juegos, robótica |
| Ejemplos | Spam, precio de coche | Segmentar clientes | AlphaGo, robots |
| Algoritmos | Regresión logística, SVM, árboles | k-means, DBSCAN, PCA | (fuera del stack del curso) |

**Todo ML es IA, pero no toda IA es ML**: reglas y lógica difusa son IA sin aprender de datos.

---

## Por tipo de análisis y por base

<!-- Gartner llama al análisis prescriptivo «la última frontera» de la analítica, porque no se limita a predecir sino que recomienda o ejecuta directamente la decisión óptima. (§5.2 y §5.3 de los apuntes) -->

| Análisis | Pregunta | Ejemplo |
|---|---|---|
| Descriptivo | ¿Qué pasó? | Informe de ventas |
| Predictivo | ¿Qué pasará? | Previsión de demanda |
| Prescriptivo | ¿Qué hacer? | Precio óptimo a fijar |

Basados en **conocimiento** (reglas explícitas, interpretable) frente a basados en **datos** (ML/DL, flexible pero caja negra).

---

## Mapa de los modelos de IA

<!-- Dentro de «basados en conocimiento» entran también los sistemas expertos (MYCIN, XCON), y dentro de Machine Learning se distinguen supervisado, no supervisado y refuerzo. (§5.3 de los apuntes) -->

```mermaid
flowchart TD
    IA[Modelos de IA] --> CONOC[Basados en conocimiento]
    IA --> DATOS[Basados en datos]
    CONOC --> REGLAS[Sistemas basados en reglas]
    CONOC --> DIFUSA[Lógica difusa]
    CONOC --> EXPERT[Sistemas expertos]
    DATOS --> ML[Machine Learning]
    DATOS --> DL[Deep Learning]
    ML --> SUP[Supervisado]
    ML --> NOSUP[No supervisado]
    ML --> REF[Refuerzo]
```

---
<!-- _class: lead -->
# 3. Automatización de tareas (RA2-c)

---

## RPA frente a IA
<style scoped>section { font-size: 22px; }</style>

<!-- RPA son las siglas de robotic process automation, automatización robótica de procesos: replica tareas humanas repetitivas en la interfaz, sin razonar sobre datos. BPM son las siglas de business process management (gestión de procesos de negocio): la capa que orquesta los flujos y conecta la decisión de la IA con la ejecución del RPA. (§6.1 de los apuntes) -->

**RPA** (*robotic process automation*): un robot software que repite en la interfaz los mismos clics y copia-pega que una persona, siguiendo siempre el mismo flujo. No entiende ni aprende.

| | RPA | IA |
|---|---|---|
| Qué hace | **Hace**: replica tareas en la interfaz | **Piensa**: reconoce patrones y decide |
| Base | Reglas predefinidas | Datos y modelos |
| Se adapta | No | Sí, con la experiencia |
| Ejemplo | Copiar datos de un email a un ERP | Clasificar si un email es urgente |

**RPA no es IA**: se complementan — la IA decide, el RPA ejecuta. IA + BPM + RPA = automatización inteligente.

---

## Agentes software
<style scoped>section { font-size: 22px; }</style>

<!-- Un agente de IA es un programa que percibe su entorno y actúa para lograr un objetivo; se ordenan de más simple a más avanzado. (§6.2 de los apuntes) -->

| Tipo de agente | Cómo decide | Ejemplo |
|---|---|---|
| Reflejo simple | Reglas `si... entonces...` directas | Termostato |
| Reflejo con modelo | Mantiene un estado interno del mundo | Robot aspiradora que "recuerda" la habitación |
| Basado en objetivos | Busca y planifica para alcanzar una meta | Navegador que elige una ruta |
| Basado en utilidad | Maximiza una utilidad (coste, tiempo, riesgo) | Ruta que minimiza peajes y tiempo |
| Con aprendizaje | Aprende de la experiencia | Motor de recomendación |

---

## Tareas cognitivas automatizables

<!-- OCR es el reconocimiento óptico de caracteres y NER el reconocimiento de entidades nombradas (named entity recognition); son las dos técnicas típicas de extracción. Google Speech-to-Text y Microsoft Azure Speech Service son ejemplos de sistemas de reconocimiento de voz que automatizan la transcripción. (§6.3 de los apuntes) -->

La IA automatiza tareas cognitivas que antes requerían juicio humano:

- **Extracción**: leer documentos (OCR), extraer entidades (NER), capturar datos de facturas.
- **Clasificación**: spam, incidencias, prioridades.
- **Reconocimiento de voz**: convertir habla en texto (transcripción, comandos de voz).
- **Generación**: redactar respuestas, resúmenes o informes (IA generativa).

---
<!-- _class: lead -->
# 4. Razonamiento impreciso: lógica difusa (RA2-d)

---

## De lo booleano a lo difuso
<!-- (§7.1 de los apuntes) -->

La lógica clásica solo admite verdadero/falso. La **lógica difusa** (Zadeh, 1965) permite grados de verdad entre 0 y 1.

Modela la **vaguedad** del lenguaje humano — la probabilidad, en cambio, modela la incertidumbre.

Ejemplo: "18 ºC es frío con 0,7" en vez de "18 ºC es frío: sí/no".

---

## Funciones de pertenencia

<!-- En scikit-fuzzy cada función tiene su propia llamada: trimf para la triangular, trapmf para la trapezoidal, gaussmf para la gaussiana y sigmf para la sigmoidal. Uso típico: triangular para variables simples, trapezoidal para intervalos, gaussiana para variables continuas suaves, sigmoidal para extremos. (§7.2 de los apuntes) -->

![w:920 center](../assets/UD02_funciones_pertenencia.svg)

Se recomiendan entre 3 y 7 curvas por variable, solapadas para que no existan huecos.

---

## El sistema de inferencia difuso (FIS)

<!-- En Sugeno/TSK la salida de cada regla no es un conjunto difuso sino una función z=f(x,y); resulta menos intuitiva que Mamdani pero más eficiente para tareas de control. (§7.4 de los apuntes) -->

```mermaid
flowchart LR
    A[Entradas crisp] --> B[Fuzzificación]
    B --> C[Reglas IF-THEN]
    C --> D[Agregación]
    D --> E[Defuzzificación]
    E --> F[Salida crisp]
```

Dos familias: **Mamdani** (salida difusa defuzzificada, la usa `scikit-fuzzy`) y **Sugeno/TSK** (salida funcional).

---

## Lógica difusa en el mundo real

<!-- El Metro de Sendai es de 1987. El autofocus de Canon usa 12 entradas (claridad y velocidad del objetivo) para sus 13 reglas. Otro caso histórico son los hornos de cemento de Dinamarca (1976) y los aires acondicionados Mitsubishi, que calientan y enfrían 5 veces más rápido con un 24 % menos de consumo. (§7.5 de los apuntes) -->

Frente a un umbral fijo, que conmuta de golpe, el control difuso gradúa la acción: menos sacudidas, desgaste y consumo.

Metro de Sendai (frenado y aceleración) · autofocus de Canon (13 reglas, 1,1 KB) · ABS de los frenos · lavadoras y aires acondicionados.

**Control de tráfico**: ajuste de semáforos según el flujo vehicular en tiempo real.

**Apoyo al diagnóstico médico**: valoración preliminar cuando los resultados de las pruebas no son concluyentes.

---

## Práctica: el problema de la propina
<!-- Resuelto y explicado paso a paso en el notebook guiado N01, que no se entrega ni puntúa. (§7.6 de los apuntes) -->

```python
calidad = ctrl.Antecedent(np.arange(0, 11, 1), 'calidad')
servicio = ctrl.Antecedent(np.arange(0, 11, 1), 'servicio')
propina = ctrl.Consequent(np.arange(0, 26, 1), 'propina')

regla1 = ctrl.Rule(calidad['mala'] | servicio['pobre'], propina['baja'])
sim.compute()
# Propina sugerida: ~20%
```

`scikit-fuzzy==0.5.0`: fija la versión, es una librería semi-mantenida.

Resuelto y explicado paso a paso en el notebook guiado [`N01`](../notebooks/UD02_N01_logica_difusa_propinas.ipynb).

---
<!-- _class: lead -->
# 5. Sistemas basados en reglas (RA2-e)

---

## El ciclo reconocer-actuar
<!-- RETE no es una sigla: es la palabra latina para «red», por la red de nodos con la que indexa las condiciones para no reevaluar todas las reglas en cada ciclo. (§8.1 de los apuntes) -->

```mermaid
flowchart LR
    A[Memoria de trabajo] --> B[Reconocer: match]
    B --> C[Agenda]
    C --> D[Resolver: salience]
    D --> E[Actuar]
    E -->|declara/retracta| A
```

Motores industriales usan el algoritmo **RETE** (Forgy, 1974) para no reevaluar todas las reglas.

---

## Encadenamiento, CLIPS y experta

<!-- CLIPS son las siglas de C Language Integrated Production System. Lo desarrolló la NASA entre 1985 y 1996, y es de dominio público desde 1996. -->

**Hacia delante** (data-driven): parte de los hechos, deduce hechos nuevos — lo usan CLIPS y `experta`.

**Hacia atrás** (goal-driven): parte de una meta y pregunta solo lo necesario — propio del diagnóstico (MYCIN).

`experta`: librería Python inspirada en CLIPS, fork de `pyknow`, motor RETE con sintaxis nativa.

---

## Reglas en el día a día

**Sistemas de recomendación**: Amazon sugiere productos con reglas sobre el historial de compras.

**Soporte al diagnóstico médico**: reglas sobre síntomas dan una recomendación preliminar antes de la atención profesional.

Ventaja frente al ML: el razonamiento es **transparente y explicable**.

---

## Práctica con experta

<!-- experta es de 2019 (versión 1.9.4) y fija frozendict==1.2, que a su vez usa collections.Mapping, eliminado en Python 3.10; por eso hace falta el parche antes del import. (§8.5 de los apuntes) -->

```python
# PARCHE para Python 3.10+
if not hasattr(collections, 'Mapping'):
    collections.Mapping = collections.abc.Mapping
from experta import *

class DiagnosticoVehiculo(KnowledgeEngine):
    @Rule(Fact(bateria="descargada"), Fact(luces="no_encienden"))
    def bateria(self):
        self.declare(Fact(causa="bateria_descargada"))
```

---

## Sistemas expertos que cambiaron su sector

<!-- DEC son las siglas de Digital Equipment Corporation, el fabricante de los ordenadores VAX, comprado por Compaq en 1998 y hoy parte de HP; CMU es Carnegie Mellon University, donde se desarrolló XCON. MYCIN usaba encadenamiento hacia atrás y factores de certeza sobre unas 500-600 reglas. La tabla no incluye Dendral (Stanford, años 70), considerado el primer sistema experto completo, dedicado a identificar moléculas orgánicas. (§8.6 de los apuntes) -->

| Sistema | Origen | Dato relevante |
|---|---|---|
| MYCIN | Stanford, 1972 | 65-70 % de acierto |
| XCON/R1 | DEC, 1978 | ~25 M$/año de ahorro |
| SID | DEC, años 80 | 93 % de puertas del VAX 9000 |

**Reglas** si el dominio está acotado y hace falta explicabilidad; **ML** si hay datos y patrones complejos.

---
<!-- _class: lead -->
# 6. Adecuación del modelo (RA2-f)

---

## Cinco criterios para elegir modelo

<!-- La regla de "empieza simple" coincide con varias fuentes: la guía de problem framing de Google, el mapa de selección de estimadores de scikit-learn y la recomendación de Azure ML de probar varios algoritmos en paralelo. Un estudio con 45 datasets tabulares (unas 10.000 muestras) mostró que los modelos basados en árboles siguen siendo estado del arte y más rápidos de entrenar que el deep learning. -->

**Datos** disponibles · **explicabilidad** exigida · **coste** de cómputo y mantenimiento · **precisión** requerida · **tiempo real** o latencia admisible.

**La regla de oro**: empieza simple. Reglas o heurística → árbol/regresión → ensamble → deep learning, solo si hace falta.

El teorema **No Free Lunch** (Wolpert y Macready, 1997): ningún algoritmo es mejor en promedio sobre todos los problemas.

---
<!-- _class: lead -->
# Caso de estudio: Robocode

---

## Robocode como sistema de resolución de problemas

**Representación**: el estado del bot y del campo de batalla en variables legibles cada turno. **Razonamiento**: reglas fijas, lógica difusa o una combinación para decidir disparo y movimiento.

**Eficiencia**: decisión en tiempo real, turno a turno. **Adecuación (CE f)**: sin datos previos, el punto de partida es la regla o heurística, no el ML.

---

## Puntos clave de la unidad

Un SRP se formaliza con estado inicial, acciones, transición, objetivo y coste; BFS/DFS/A* recorren el espacio de estados con garantías distintas. Los modelos se clasifican por aprendizaje, análisis y base (conocimiento/datos).

RPA hace, la IA piensa; la difusa modela vaguedad, las reglas ejecutan reconocer-actuar. Elegir modelo (CE f): datos, explicabilidad, coste, precisión, tiempo real — empieza simple.

---

## La unidad en la práctica

**4 entregas**: `N02` control difuso (`scikit-fuzzy`) · `N03` sistema de reglas (`experta`) · `T01` preparar el entorno · `T02` Robocode Tank Royale. El notebook guiado `N01` (propina) no se entrega.

**`T02` · Robocode** es la de más peso, del 23 de noviembre al 3 de diciembre. `T01` es **hecho / no hecho**, como los talleres de GitHub y Markdown de la UD00.

---

## Evaluación

<!-- La exigencia de un 5 en cada RA viene del art. 5.1 de la Orden 8/2025 (la calificación depende de la consecución de los RA) y de las Instrucciones 26-27, que impiden aprobar un módulo con algún RA no superado. (§17 de los apuntes) -->

| Peso | Instrumento |
|---|---|
| 40 % | `T02` Robocode + `N02` y `N03` |
| 60 % | Prueba escrita del RA2 |

Hace falta un **5 o más** en el RA para superarlo.

---
<!-- _class: lead -->
# ¿Preguntas?

Diapositivas, apuntes y talleres en el sitio del módulo.
