# Guía de estudio — Final PDP (Funcional + Lógico + Objetos)

> Armada a partir de tus resúmenes de clase y los TPs. **No resuelve los modelos de examen**: te dice qué tipo de cosas toman y cómo contestarlas.
> Condición de aprobación (según los modelos): **≥60% total y ≥50% en cada paradigma**. O sea: no alcanza con ser fuerte en uno solo. Tratá de que los tres estén parejos.
> Después de repasar cada paradigma, mirá la **sección 8**: qué se repite en los 8 finales/modelos y cómo contestar cada tipo de consigna.
> Regla de oro de las respuestas: **puntual**. Una respuesta demasiado general es tan mala como una incompleta.

---

## 0. Cómo estudiar esto

1. **Primero la tabla transversal (sección 1)**: es lo que conecta los tres paradigmas y lo que más aparece en las preguntas teóricas ("¿qué es X y cómo se ve en cada paradigma?").
2. **Por paradigma, en este orden**: conceptos (qué es, **por qué existe** y el razonamiento) → ejemplo explicado → "cómo aparece en el examen" → trampas V/F. **No memorices solo la definición**: lo que piden justificar es el *porqué*.
3. **Practicá escribiendo**, no leyendo. Para cada concepto, tapá la definición y escribila con tus palabras en 2 líneas. Si no podés en 2 líneas, no lo entendiste puntual.
4. **Código: a mano y sin ayuda.** El examen se resuelve en papel. Escribí a mano: una función con orden superior, un predicado con `forall`/`findall`/`not`, y una clase Wollok con su test.
5. **Pregunta teórica = definición + para qué sirve + ejemplo corto + (si piden) comparación**. Ejemplo corto = una línea de código o un caso concreto del enunciado.
6. **Para las preguntas de "justificá"**: afirmá, razoná con el concepto exacto (nombrándolo) y cerrá con la consecuencia. Tres frases alcanzan.
7. **Plan sugerido (ajustalo a tus días)**:
   - Día 1: sección 1 + Funcional completo + ejercicios a mano.
   - Día 2: Lógico completo + ejercicios a mano.
   - Día 3: Objetos completo (incluye diagrama de clases) + ejercicios a mano.
   - Día 4: repasar trampas V/F de los tres + hacer los dos modelos **vos**, cronometrada, y corregir con tus apuntes.
   - Último día: solo tablas y definiciones (secciones 1 y 8).

---

## 1. Tabla transversal (lo que se repite en los tres paradigmas)

| Concepto | Funcional (Haskell) | Lógico (Prolog) | Objetos (Wollok) |
|---|---|---|---|
| **Unidad básica** | Función | Predicado (hechos y reglas) | Objeto que entiende mensajes |
| **Cómo se "ejecuta"** | Evaluar una expresión (reducción) | Hacer una consulta; el motor busca por unificación y backtracking | Enviar un mensaje a un objeto |
| **Declaratividad** | Se describe *qué* se calcula (composición, orden superior), no el paso a paso | Se describe *qué* es verdad (relaciones); el motor encuentra las respuestas | Se delega en el objeto lo que sabe hacer; se evita el "cómo" desde afuera |
| **Polimorfismo** | Paramétrico (`a`) y ad-hoc (typeclasses); también funciones como valores | Functores y predicados que unifican con patrones distintos | Objetos distintos entienden el mismo mensaje y quien lo envía no los distingue |
| **Efecto / estado** | No hay efecto: transparencia referencial. El "estado" viaja como argumento | No hay asignación: unificación. Una variable ligada no cambia | Hay estado (atributos) y efecto colateral; se controla con encapsulamiento |
| **Abstracción** | Funciones de orden superior, composición, aplicación parcial | Predicados auxiliares, functores para agrupar datos | Clases, interfaz vs implementación, delegar |
| **Cohesión / acoplamiento** | Función que hace una sola cosa; no depender de detalles internos de otra | Predicado con una sola responsabilidad; no repetir lógica | Cada objeto con una responsabilidad; depender de mensajes, no de la estructura interna |
| **Testing** | Probar funciones puras con casos (sin dependencias) | PlUnit: `test`, `fail`, `nondet`, `set`; clases de equivalencia | `assert`, objetos anónimos/stubs, fixtures; clases de equivalencia |
| **Gap semántico** | Mínimo: el código se parece a la definición matemática | Mínimo: el código se parece al enunciado (reglas) | Se reduce modelando el dominio con objetos que hablan el lenguaje del problema |
| **Colecciones** | `map`/`filter`/`fold`, listas por comprensión | `findall`, `member`, `forall`, `length`, `sumlist`… | `filter`/`map`/`sum`/`any`/`all`/`forEach` con bloques |
| **Errores** | Tipos (el compilador detecta); datos que representan fallas | Falla de la consulta = "no" (universo cerrado) | Excepciones (`throw`/`try`/`catch`), mejor que códigos de error |

**Pregunta tipo**: "Comparar X en dos paradigmas". Estructura: *una frase por paradigma + un ejemplo corto por paradigma + la diferencia clave en una frase*.

---

---

## 2. FUNCIONAL (Haskell)

> **Cómo leer esta sección**: cada concepto tiene (1) **qué es**, (2) **por qué existe / qué problema resuelve** (el razonamiento, que es lo que piden justificar en el final), (3) un **ejemplo explicado paso a paso** y (4) **cómo aparece en el examen / trampas**. Está armada sobre tus módulos 1 a 7 y la entrega 2 del TP (videojuegos).

### 2.0 La idea de fondo: qué es "programar" en este paradigma

**Qué es.** En el paradigma funcional un programa es una **función**: una transformación de una entrada en una salida. La metáfora de la cátedra es la **calculadora**: ingresás un valor, la calculadora lo transforma y te devuelve otro. La salida depende **exclusivamente** de la entrada.

**Por qué importa.** En el paradigma imperativo, un programa es una secuencia de pasos que va modificando posiciones de memoria (variables). Para entender qué hace una línea, tenés que saber qué pasó en todas las anteriores. En el funcional, para entender una expresión alcanza con mirar la expresión: no hay "historia" oculta. Todo lo que sigue (transparencia referencial, lazy evaluation, composición) es consecuencia de esta decisión.

**Declarativo vs procedimental (de la introducción de la materia):**

| | Procedimental | Declarativo |
|---|---|---|
| Qué dice | **Cómo** resolver el problema (paso a paso) | **Qué** características tiene la solución |
| Orden | Hay un orden de ejecución definido | La secuencia pierde relevancia |
| Control | Más control sobre el algoritmo | Menos control, menos cosas en las que pensar |
| Verificación | Más puntos donde equivocarse | Necesita un mecanismo externo (el motor/evaluador) para resolver |

*Ejemplo explicado.* Para quedarte con los números pares de una lista:
- Procedimental: recorrés con un índice, mirás cada elemento, si es par lo copiás a otra lista, avanzás el índice… (muchos puntos para equivocarse: índices, tamaño del arreglo).
- Declarativo: `pares = filter even`. No decís cómo se recorre ni en qué orden; solo **qué** querés (los que cumplen `even`).

**Declaratividad ≠ expresividad (muy preguntado):**
- **Expresividad**: qué tan **clara y poco compleja** es la solución para quien la lee (nombres buenos, estructura clara).
- **Declaratividad**: cuánta información sobre el **cómo** se omite; la secuencia no importa.
- Son **independientes**: una solución puede ser declarativa pero ilegible (composición enroscada, nombres como `f`, `g`) o expresiva pero procedimental. Por eso en el examen, cuando preguntan "¿es más declarativa?" y "¿es más expresiva?", se responden **por separado**.

**Gap semántico**: la distancia entre el lenguaje del problema (el del usuario/programador) y el lenguaje que ejecuta la máquina. Los lenguajes fueron incorporando abstracciones para **acortar** ese gap. Un buen programa funcional queda parecido a la definición del problema ("los clientes que deben más de 300" ≈ `filter ((> 300) . deuda) clientes`).

### 2.1 Transparencia referencial, unicidad y variables

**Unicidad — qué es.** Para que algo sea una **función matemática**, a cada valor de entrada (dominio) le tiene que corresponder **una sola** salida (imagen). Si para el mismo input puedo obtener dos resultados distintos, no es una función.
- *Por qué importa*: es la condición mínima para poder razonar sobre un programa como se razona sobre una ecuación.
- *Ejemplo*: `doble 4` siempre es `8`. Si existiera un `f 4` que a veces da `8` y a veces `9`, no cumpliría unicidad.

**Transparencia referencial — qué es.** Una solución tiene transparencia referencial si **en cualquier punto del programa puedo reemplazar una expresión `E` por su valor `V` sin cambiar el resultado**, sin importar el contexto ni el orden de evaluación.
- Se cumple si `f 1` **siempre** da lo mismo → puedo escribir `1` donde dice `f 1`.
- **No** se cumple si `f 1` puede dar `1` o `2` según una variable global o un estado: ahí el valor depende de "algo más" que la entrada.

**Por qué importa (ventajas, se piden en el final):**
1. **Más fácil demostrar que el programa es correcto / más fácil testear**: probás cada función con entradas y salidas, sin preparar un "estado" previo.
2. **Se puede calcular una vez y cachear** (mejor performance): como la misma expresión da siempre el mismo valor, no hace falta recalcularla.
3. **No importa cuándo se evalúa** la expresión: esto es lo que habilita la **evaluación diferida** (sección 2.8).

**Relación con efecto colateral.** Un **efecto colateral** es que una operación cambie algo fuera de su resultado (una variable global, un archivo, un objeto). El efecto rompe la transparencia referencial. En Haskell **no hay efecto**: "modificar" una estructura es devolver una **copia nueva** (ver `cambiarCriterioEstudio` en 2.6).

**Variable: imperativo vs funcional**

| | Imperativo | Funcional |
|---|---|---|
| Qué es | Una **posición de memoria** | Una **incógnita matemática** |
| Para qué sirve | Guardar valores intermedios | Representar un valor desconocido o aún no calculado |
| Reasignar | El valor nuevo pisa al anterior | **No tiene sentido**: `x = x + 1` no es válido (sería una ecuación imposible) |
| `x = 2` y `x = 3` | Dos asignaciones en el tiempo | Dos puntos distintos del dominio |

*Por qué importa*: sin variables mutables **no hay bucles con contador** → el control se hace con **recursividad** y con funciones de orden superior (2.7 y 2.5). El estado, si hace falta, **viaja como parámetro** (2.7).

**Variable asociada a un valor (constante).** Una "variable" sin parámetros no es una función: es un **nombre para un valor** (`edadSeniorBurns = 120`). Sirve para legibilidad.

> **Trampa V/F típica:** "En Haskell puedo modificar el valor de una variable" → **Falso**: no hay asignación destructiva; "modificar" = crear un valor nuevo.

### 2.2 Tipos básicos, definición de funciones y aplicación

- **Tipos básicos**: `Int` (entero), `Float` (decimales), `Bool`, `Char`, `String` (= `[Char]`).
- **Firma** (opcional pero recomendada) + **cuerpo**:
```haskell
aproboAlumno :: Int -> Bool      -- recibe Int, devuelve Bool
aproboAlumno nota = nota >= 6    -- el "=" es igualdad matemática, no asignación
```
  - `nota` es una **incógnita**: no tiene valor hasta que se aplica la función.
- **Aplicación**: notación **prefija**, sin paréntesis ni comas: `doble 4`. La expresión se **reduce** hasta un valor irreductible: `doble 4 ⇒ 2 * 4 ⇒ 8`.
- **Chequeo estático de tipos + inferencia**: el compilador verifica tipos **antes de ejecutar** y puede **inferirlos** aunque no los escribas. Detecta: (1) un valor de tipo incorrecto en una expresión (`"pepe" * x`), (2) una firma que no coincide con el cuerpo, (3) pasar un parámetro de tipo incorrecto (`doble "2"`). Ser estático no es propio del paradigma, es del **lenguaje** (hay lenguajes funcionales dinámicos).

### 2.3 Guardas y pattern matching (definir por casos)

**Guardas — qué son.** Permiten definir una función **por casos**, igual que una función matemática "por trozos". Se evalúan **de arriba hacia abajo** y se aplica la primera que da `True`. `otherwise` siempre se cumple, por eso va **al final**.
```haskell
max x y | x > y     = x
        | otherwise = y
```

**Uso inadecuado de guardas — por qué es un error conceptual.** Si el resultado que querés *es* una expresión booleana, no necesitás elegir entre `True` y `False`: la expresión ya vale `True` o `False`. Usar guardas solo para devolver `True`/`False` agrega código sin agregar información.
```haskell
-- MAL: la guarda repite lo que la condición ya dice
puedoAvanzar color | color == "verde" = True
                   | otherwise        = False
-- BIEN
puedoAvanzar color = color == "verde"
```
*Cómo lo piden*: "mejorá esta función" → casi seguro hay una guarda que devuelve booleanos, o un `if` que devuelve `True`/`False`.

**Pattern matching — qué es y por qué.** Es **descomponer un valor según su forma** y dar un caso por cada forma. Es la herramienta natural para listas, tuplas y tipos propios, porque el código **tiene la misma forma que el dato**. Los patrones se prueban **de arriba hacia abajo**; el orden importa.
```haskell
factorial 0 = 1                       -- patrón literal
factorial n = n * factorial (n - 1)   -- patrón variable (cualquier otro caso)
```

**Patrones de listas** (la cola `xs` **siempre es una lista**):

| Patrón | Qué reconoce |
|---|---|
| `[]` | lista vacía |
| `(x:xs)` | al menos un elemento; `x` cabeza, `xs` cola. En `[1,2,3]`: cabeza `1`, cola `[2,3]` |
| `(x:y:ys)` | al menos dos elementos |
| `[x]` | exactamente uno |
| `[x, y]` | exactamente dos |
| `_` | variable anónima: "no me importa este valor" |

`[1,2,3]` es azúcar sintáctico de `1:(2:(3:[]))`.

### 2.4 Modelado de datos: listas, tuplas, `type`, `data`, records

**Lista vs tupla**

| | Lista `[a]` | Tupla `(a, b)` |
|---|---|---|
| Tipos de los elementos | **Homogéneos** (todos iguales) | **Heterogéneos** (pueden ser distintos) |
| Cantidad | Variable, puede ser infinita | **Fija** |
| Estructura | Recursiva (vacía o cabeza + cola) | No recursiva |
| Funciones | `head`, `tail`, `length`, `sum`, `++`, `take`, `drop`, `!!`, `reverse`, `elem` | `fst`, `snd` (solo para pares) |

Generar listas: `[1..10]`, `[1,3..16]`, `[8,7..(-2)]`, `[1..]` (infinita).

**Sinónimo de tipo (`type`) — qué es.** Es un **alias**: `type Nombre = String`. Para el compilador `Nombre` y `String` son exactamente lo mismo. **No crea un tipo nuevo ni da seguridad extra**; sirve para **acercar el código al dominio** (expresividad).
- Un `type` también puede darle nombre a un **tipo de función**: `type Evento = Videojuego -> Videojuego` significa "un evento es una función que transforma un videojuego". Esto es clave: en este paradigma **las funciones son datos** y se las modela como tales.

**`data` — qué es y por qué.** Crea un **tipo propio** con uno o más **constructores**.
```haskell
data Persona = Persona String Int        -- el tipo Persona, constructor Persona (String, Int)
nombre (Persona n _) = n                 -- pattern matching para "sacar" el dato
```
*`data` vs tupla*: una tupla `(String, Int)` es genérica (acepta cualquier par así); `Persona` **documenta la intención** y hace que las funciones solo acepten personas (mejor expresividad y chequeo de tipos).

**Record syntax — qué es y ventajas.** Nombra los campos: `data Alumno = Alumno { nombre :: String, legajo :: Int }`.
- Genera **automáticamente** las funciones de acceso (`nombre`, `legajo`).
- Al construir, podés poner los campos **en cualquier orden**.
- Permite **copiar con cambios** (record update): `alumno { legajo = 5 }` devuelve un alumno **nuevo**; el original no se toca (**sin efecto colateral**).

**Múltiples constructores**: `data Color = Rojo | Amarillo | Azul` (enumeración). Pattern matching por constructor; `_` para "el resto".

**`deriving (Show, Eq, Ord, Enum)`**: le pide a Haskell que genere esas instancias automáticamente. Sin `Show` no podés imprimir el valor; sin `Eq` no podés compararlo con `==`. Si el `data` tiene un campo que es una **función**, no se puede derivar `Show` ni `Eq` (las funciones no tienen esas instancias — ver 2.9).

### 2.5 Composición, aplicación parcial y currificación (el núcleo del paradigma)

#### Composición
**Qué es.** Construir una **función nueva** aplicando funciones en cadena. Matemáticamente `g(f(x)) = (g ∘ f)(x)`; en Haskell `g . f`. Primero se aplica `f` y después `g`, pero **se escribe al revés** (`g . f`), de derecha a izquierda.

**Restricción de tipos**: la **imagen de `f` debe coincidir con el dominio de `g`**.

**Por qué importa.** Permite armar soluciones **sin nombrar el parámetro** y **reutilizando funciones chiquitas** (cada una con un solo objetivo). El resultado se lee como una receta.

*Ejemplo explicado — "¿la longitud del nombre es par?":*
```haskell
nombrePar :: String -> Bool
nombrePar = even . length
```
- `length :: String -> Int` (cuenta letras).
- `even :: Int -> Bool` (¿es par?).
- La imagen de `length` (`Int`) es el dominio de `even` (`Int`) → componen. La función resultante es `String -> Bool`, que es lo que necesitábamos.

*Con tres funciones:* `esMenorEdad = not . mayorDeEdad . edad` (se ejecuta `edad`, luego `mayorDeEdad`, luego `not`).

**Acoplamiento (concepto que acompaña a la composición).** Es el grado en que dos componentes se **conocen**. `esMayorEdad = mayorDeEdad . edad` depende de `edad` (necesariamente), pero solo de su **interfaz** (recibe una `Persona`, devuelve un `Integer`), **no de cómo está implementada**. Si `Persona` pasa de `(String, Integer)` a `(String, Integer, String)` y solo cambiás `edad`, `esMayorEdad` **no se toca**. Eso es acoplamiento **bajo**.

#### Aplicación parcial
**Qué es.** No pasarle a una función **todos** los argumentos que espera: el resultado es **una nueva función** que espera los que faltan.
```haskell
mod 6 4   -- aplicación total → 2
mod 6     -- aplicación parcial → función Int -> Int ("resto de dividir 6 por n")
```
**Por qué importa.** Te da funciones nuevas **gratis**, listas para pasarlas a `map`/`filter` o componerlas, sin escribir lambdas ni definiciones extra.
*Operadores:* `(1 +)` o `(+ 1)` es "sumale 1"; `(2 *)` es el doble; `(^ 2)` es el cuadrado. En operadores **conmutativos** (`+`, `*`) el lado no importa; en `^`, `-`, `/` **sí**: `(2 ^)` ≠ `(^ 2)`.

**La regla que hay que tener clara:** el operador `.` compone **funciones**; a cada lado tiene que haber una **función**. Una función con un argumento que falta (aplicada parcialmente) **sigue siendo función**; con todos sus argumentos aplicados, es un **valor** (número, bool, lista...) y ya no se puede componer.

*Cómo se lee la precedencia:* la **aplicación de función** se evalúa **antes** que `.`. Por eso `f . g x` es `f . (g x)`, nunca `(f . g) x`.

| Expresión | Se lee | ¿Anda? | Por qué |
|---|---|---|---|
| `(* 50) . max 2` | `(* 50) . (max 2)` | ✅ | `max 2` espera un argumento más → es función `Int -> Int`; `(* 50)` también → componen |
| `(* 50) . max 2 horas` | `(* 50) . (max 2 horas)` | ❌ | `max 2 horas` ya es un **número**; `.` recibe una función y un número → error de tipos |
| `((* 50) . max 2) horas` | aplicar la composición a `horas` | ✅ | Primero se arma la función compuesta, **recién después** se la aplica |
| `(* 50) (max 2 horas)` | sin composición | ✅ | Aplicación común, anidada |

**Ejemplo completo, paso a paso** (costo de estacionamiento: mínimo 2 horas, $50 por hora):
```haskell
costoEstacionamiento :: Int -> Int
costoEstacionamiento = (* 50) . max 2
```
- `costoEstacionamiento 1`: primero `max 2 1 = 2` (se cobra el mínimo), después `2 * 50 = 100`.
- `costoEstacionamiento 5`: `max 2 5 = 5`, después `5 * 50 = 250`.
- La versión **con parámetro** es equivalente: `costoEstacionamiento horas = (* 50) (max 2 horas)`. Sacar `horas` de los dos lados (eta reduction) da la de arriba.

**Más ejemplos para practicar la lectura** (en cada uno: ¿qué es función y qué es valor?)
```haskell
siguienteDelDoble = (+ 1) . (* 2)        -- Int -> Int: primero duplica, después suma 1
siguienteDelDoble 5                       -- 11

cantidadDePares = length . filter even   -- [Int] -> Int
-- `filter even` espera la lista (le falta un argumento) → es función; `length` también.
cantidadDePares [1,2,3,4]                 -- 2

-- ❌ cantidadDePares = length . filter even [1,2,3,4]
--    `filter even [1,2,3,4]` ya es una lista (valor) → no se puede componer.

esPalabraLarga = (> 5) . length          -- String -> Bool
esPalabraLarga "paradigma"                -- True

empiezaConP = ('p' ==) . head            -- String -> Bool
```
**Chequeo rápido antes de componer:** (1) escribí la firma de cada lado; (2) ¿la **salida** de la función de la derecha coincide con la **entrada** de la de la izquierda?; (3) ¿alguno de los lados tiene **todos** sus argumentos ya aplicados? Si sí, es un valor y no compone.

#### Currificación — por qué existe la aplicación parcial
**Qué es.** Una función está **currificada** si recibe sus argumentos **de a uno** (`a -> b -> c`), en lugar de una tupla (`(a, b) -> c`).

|  | Sin currificar | Currificada |
|---|---|---|
| Firma | `f :: (a, b) -> c` | `f :: a -> b -> c` |
| Aplicación parcial | ❌ no se puede | ✅ se puede |
| Parecida a | C, Pascal | Haskell nativo |

**El razonamiento (lo que se pide justificar):** en Haskell `->` **asocia a la derecha**: `suma :: Int -> Int -> Int` es `Int -> (Int -> Int)`. O sea: `suma` **no recibe dos números; recibe un número y devuelve una función** que espera el segundo. Por eso `suma 1` es válido: es una función. La aplicación parcial **no es un truco aparte**: es consecuencia de que toda función es de un solo parámetro.

**Origen — cálculo lambda (Alonzo Church, 1937).** En cálculo lambda *todas* las funciones tienen un solo parámetro: la suma es `λx.(λy. x + y)` (dado `x`, devuelve una función que dado `y` devuelve `x + y`). Haskell se basa en esto. El nombre "currificar" es por **Haskell Curry**.

**`curry` y `uncurry`**: convierten entre las dos formas. `curry suma 1` (de tupla a currificada) permite aplicar parcialmente una función que estaba definida con tupla; `uncurry (+) (3,4)` hace lo inverso.

**Eta reduction (del TP).** Si una definición termina con el parámetro aplicado **solo al final** de una función, se puede **sacar el parámetro** de ambos lados: `f x = g (h x)` ⇒ `f = g . h`. Útil porque compone en vez de nombrar parámetros.
- ✅ Se aplica cuando el último parámetro aparece **una sola vez, al final**.
- ❌ No se aplica si el parámetro aparece **más de una vez** o **no está al final** (hay que reacomodar con `flip`, `.`, etc., o dejarlo explícito si queda ilegible).
- Si queda **menos legible**, no conviene aplicarla.

### 2.6 Funciones como datos: transformaciones y "sin efecto colateral"

**Idea.** Como las funciones son valores, se pueden **guardar en listas, pasar como parámetro, devolver** y **modelar con `type`**. Dos patrones aparecen en el TP y en los finales:

1. **Función-criterio** (`a -> Bool` o `a -> Number`): el comportamiento que *varía* se pasa como dato. En tu apunte, el `Alumno` tiene un campo `criterioEstudio :: Parcial -> Bool` (`estudioso`, `cabulero`, `hijoDelRigor 5`).
2. **Transformación** (`T -> T`, misma entrada y salida): un `Evento` es `Videojuego -> Videojuego`; `cumplirAnios` o `caminar 10` son `Persona -> Persona`. Como entran y salen del mismo tipo, **se pueden encadenar** con composición o con un `fold`.

**Sin efecto colateral — ejemplo explicado.**
```haskell
cambiarCriterioEstudio nuevoCriterio alumno = alumno { criterioEstudio = nuevoCriterio }
```
No "modifica" al alumno: devuelve **otro** alumno idéntico salvo el criterio. El original queda igual (transparencia referencial).

**Aplicar una lista de transformaciones en cadena** (patrón del TP): `aplicarEventos eventos juego = foldl (\acum evento -> evento acum) juego eventos`. El juego inicial es el **acumulador** (la semilla); cada evento recibe el resultado del anterior. Es el reemplazo funcional del `for` que va pisando una variable.

### 2.7 Recursividad

**Qué es.** Una función que **se llama a sí misma**. Reemplaza a `while`/`for`, que en el imperativo necesitan una variable que cambia. Toda recursión necesita:
- **Caso base**: corta la recursión.
- **Caso recursivo**: se llama con un valor **más cercano al caso base**.

**Por qué funciona (inducción).** Es la metáfora del dominó: si cae la primera ficha (caso base) y cada ficha tira a la siguiente (caso recursivo), caen todas. Si el caso recursivo **no se acerca** al base, la recursión nunca termina.

*Ejemplo explicado — `length`:*
```haskell
length []     = 0              -- caso base: lista vacía mide 0
length (_:xs) = 1 + length xs  -- caso recursivo: 1 por la cabeza + lo que mide la cola
```
Reducción: `length [7,8] ⇒ 1 + length [8] ⇒ 1 + (1 + length []) ⇒ 1 + (1 + 0) ⇒ 2`.

**Estado como argumento.** Sin variables mutables, lo que en imperativo sería una variable que cambia (un contador, un acumulador) pasa a ser un **parámetro extra** que se actualiza en cada llamada. En `primo`, `minimo` y `maximo` son el "estado" de la búsqueda:
```haskell
noHayDivisores minimo maximo n
  | minimo `esDivisorDe` n = False
  | minimo == maximo       = True
  | otherwise              = noHayDivisores (minimo + 1) maximo n   -- el estado avanza
```

**Patrón común.** Muchas recursiones sobre listas hacen siempre lo mismo (recorrer y aplicar algo): ahí nace el orden superior.

### 2.8 Orden superior (el tema más tomado)

**Qué es.** Una función es de **orden superior** si **recibe una función como parámetro o devuelve una función**.
- `filter even xs`: `filter` es de orden superior (recibe `even`); `even` es de primer orden.
- `(.)` también es de orden superior (recibe dos funciones y devuelve otra).

**El problema que resuelve: baja cohesión.** Mirá tres funciones que mezclan *dos* responsabilidades (recorrer la lista **y** decidir quién entra):
```haskell
clientesPalindromos (c:cs) | (palindromo . nombre) c = c : clientesPalindromos cs
                           | otherwise               = clientesPalindromos cs
clientesQueDeben plata (c:cs) | ((> plata) . deuda) c = c : clientesQueDeben plata cs
                              | otherwise             = clientesQueDeben plata cs
```
El esquema es **idéntico**: solo cambia el criterio. La solución es **separar** el recorrido del criterio y **pasar el criterio como parámetro**: eso es `filter`. Resultado: dos funciones, **cada una con un solo objetivo** (alta cohesión).

**Beneficios que se piden justificar:**
1. **Cohesión**: `filter` solo recorre y filtra; el criterio solo decide si un elemento entra.
2. **Acoplamiento bajo**: `filter` solo conoce el tipo `(a -> Bool)`, no cómo está hecho el criterio. Si hay un error en `palindromo`, no se toca `filter`.
3. **Testing más simple**: probás el criterio con **un** cliente, sin armar una lista.
4. **División del trabajo**: una persona hace `filter`, otras hacen criterios; solo coordinan la interfaz `a -> Bool`.
5. **Reutilización**: el mismo `filter` sirve para cualquier criterio (sin copy-paste).
6. **Más declarativo**: no decís el orden de recorrido ni cabeza/cola; solo el criterio.

**Escala de declaratividad** (del módulo 5): pseudocódigo (índices, memoria) → recursión (desaparecen los índices pero seguís separando cabeza/cola y casos) → `filter` (solo el criterio): **máxima declaratividad**.

**Las funciones de orden superior que tenés que saber de memoria**

| Función | Tipo | Qué hace | Ejemplo |
|---|---|---|---|
| `filter` | `(a -> Bool) -> [a] -> [a]` | Se queda con los que **cumplen** el criterio | `filter ((> 40) . edad) clientes` |
| `map` | `(a -> b) -> [a] -> [b]` | **Transforma** cada elemento (la lista resultante puede ser de otro tipo) | `map nombre clientes` |
| `all` | `(a -> Bool) -> [a] -> Bool` | ¿**todos** cumplen? (`all f = and . map f`) | `all even [2,4,6]` |
| `any` | `(a -> Bool) -> [a] -> Bool` | ¿**alguno** cumple? (`any f = or . map f`) | `any ((> 1000) . deuda) clientes` |
| `foldl`/`foldr` | ver abajo | **Reducen** la lista a un solo valor | `foldr (+) 0 [4,5,8]` |
| `flip` | `(a->b->c) -> b -> a -> c` | Invierte el orden de los dos primeros parámetros | `filter (flip haceMasDe 25) ciudades` |
| `($)` | `(a -> b) -> a -> b` | Aplica una función; evita paréntesis | `show $ head [1,2]` |

Los **paréntesis** en `(a -> Bool)` son obligatorios en el tipo: sin ellos Haskell leería tres parámetros (`a`, `Bool`, `[a]`).

**`map` devuelve una lista de funciones** si le pasás una función de dos parámetros: `map (+) [1,2,3]` ⇒ `[(1+), (2+), (3+)]` (aplicación parcial + currificación).

**`fold` — reducción.** Combina todos los elementos con una **operación binaria**, "intercalándola": `[4,5,8]` con `(+)` es `4 + 5 + 8`. Con **semilla** (`foldl`/`foldr`) la lista vacía devuelve la semilla (elemento neutro: `0` para suma, `1` para producto, `[]` para concatenar). Sin semilla (`foldl1`/`foldr1`) **fallan con la lista vacía**.
- `foldl` asocia a **izquierda** y la semilla va a la izquierda: `(((1*4)*5)*8)`. Tipo `(b -> a -> b) -> b -> [a] -> b` (primero acumulador, después elemento).
- `foldr` asocia a **derecha** y la semilla va a la derecha: `(4*(5*(8*1)))`. Tipo `(a -> b -> b) -> b -> [a] -> b` (primero elemento, después acumulador).
- Con operaciones **no conmutativas/asociativas** da distinto: `foldl1 (/) [8,2,2] = 2.0` pero `foldr1 (/) [8,2,2] = 8.0`.

**`foldl` vs `foldr` — el razonamiento completo (pregunta de final frecuente):**
```haskell
foldr f i []     = i
foldr f i (x:xs) = f x (foldr f i xs)     -- queda "f x _" PENDIENTE hasta que vuelva la recursión

foldl f i []     = i
foldl f i (x:xs) = foldl f (f i x) xs     -- la llamada recursiva es lo ÚLTIMO que se hace
```
- **`foldl` es recursivo a la cola** (tail recursion): el resultado parcial `(f i x)` pasa como **nueva semilla**; no queda nada pendiente, así que no hace falta guardar estado → memoria constante, **no hay Stack Overflow** en listas enormes.
- **`foldr` no es recursivo a la cola**: cada paso deja una operación pendiente (`1 + (2 + (3 + …))`) → con 10.000 elementos hay 10.000 operaciones apiladas → puede dar Stack Overflow.
- **Pero con listas infinitas se invierte la ventaja:**
  - `foldl` **solo puede devolver algo en el caso base** (lista vacía), porque en el caso recursivo solo se llama a sí mismo. Con una lista infinita **nunca llega** → no termina.
  - `foldr` puede devolver en **cualquier paso**: si `f x` ya determina el resultado sin necesitar el segundo argumento, gracias a la **evaluación diferida** nunca se evalúa `foldr f i xs`.
```haskell
foldr (&&) False (repeat False)   -- False: False && _ = False, no mira el resto → TERMINA
foldl (&&) False (repeat False)   -- necesita llegar a [] → NO termina
```
> En una frase: **`foldl` solo puede devolver cuando la lista se terminó; `foldr` puede devolver en cualquier paso.**

| Situación | Conviene |
|---|---|
| Lista finita, operación que no puede cortocircuitar (suma, producto) | `foldl` |
| Lista potencialmente infinita / operación que puede cortar antes | `foldr` |

**Aplicar una lista de funciones en cadena.** `foldr ($) 0 [(^6), (2*), (1+)]` ⇒ `(^6) $ (2*) $ (1+) $ 0` ⇒ 64: aplica de **derecha a izquierda**. Con `foldl` hay que usar `flip ($)` porque `foldl` pasa primero la semilla: `foldl (flip ($)) 0 [(1+), (2*), (^6)]` (aplica de izquierda a derecha). Esto es lo que usás para aplicar **una lista de transformaciones** (`Persona -> Persona`, `Videojuego -> Videojuego`) a un valor.

**`flip` como adaptador.** Si `haceMasDe :: Ciudad -> Float -> Bool` pero `filter` necesita una función que reciba **la ciudad al final**, `flip haceMasDe 25` fija el `25` y deja pendiente la ciudad, **sin modificar** la definición original.

### 2.9 Lambdas y `where`

**Qué es una lambda.** Una **función anónima**: `\x -> x * x`, `\x y -> x + y`. Se define **en el lugar de uso**, sin nombre. Viene del cálculo lambda (`λx.x*x`; la barra `\` es la letra λ).

**`where`.** Definición local con nombre dentro de una función (`where discriminante = b*b - 4*a*c`): se entiende mejor y no contamina el ámbito global. Lo que se define en `where` puede usar los parámetros de la función (**clausura**: la función local "captura" lo que la rodea).

**Cuándo usar lambda y cuándo no (en la cursada se prefiere composición/aplicación parcial):**

| Situación | Qué hacer | Ejemplo |
|---|---|---|
| Se puede resolver con composición y aplicación parcial | **Preferirlas** (muestran más dominio del paradigma) | `filter ((> 40) . edad) cs` en vez de `filter (\c -> edad c > 40) cs` |
| La lambda solo repite una función existente | **Sacarla** | `filter even` en vez de `filter (\x -> even x)` |
| La condición no se expresa limpio con composición (por ejemplo un `||`) | **Lambda** | `filter ((\e -> e < 20 \|\| e > 60) . edad) cs` |
| Hay que **adaptar el orden** de parámetros | `flip` o lambda | `flip deudaSupera 100000` |
| Operar sobre **tuplas** | Lambda con pattern matching | `map (\(a, b) -> a + b) pares` |
| Función binaria de un `fold` que no se arma con composición | Lambda | `foldl (\total g -> total + cuerdas g) 0 guitarras` |
| La lógica tiene **nombre claro** o se **reutiliza** | **Función con nombre** (`where` o top-level) | |

**Regla general:** si podés nombrar bien la lógica, nombrala como función. Si no hay un nombre claro o es ad-hoc y no se reutiliza, lambda.

### 2.10 Evaluación diferida (lazy evaluation) y listas infinitas

**Qué es.** Haskell evalúa un argumento **solo cuando su valor se necesita**, no antes. La contraria es la evaluación **ansiosa** (C, Java): evalúa todos los argumentos primero.

**Metáfora de la cátedra:** pedirle 10 cm de cable al ferretero. La ansiosa desenrolla el rollo de 100 m y después corta; la diferida corta directamente los 10 cm.

**Por qué es posible.** Por la **transparencia referencial**: como no hay efecto colateral, **cambiar el orden de evaluación no cambia el resultado**, así que puedo posponer una evaluación o no hacerla nunca. En C no se puede porque evaluar en otro orden podría cambiar el estado del programa.

**Qué permite.** Definir estructuras **potencialmente infinitas** (`[1..]`, `repeat 5`, `muchosDe n = n : muchosDe n`) y usarlas **mientras el algoritmo converja** (solo consuma una parte).
```haskell
(head . muchosDe) 5           -- 5      ✓ solo se pide el primer elemento
(sum . take 10 . muchosDe) 5  -- 50     ✓ se piden 10 elementos
(sum . muchosDe) 5            -- diverge ✗ hay que sumar infinitos
```

**Cómo responder "¿se puede evaluar X con una lista infinita?"** (se pregunta en 4 de 6 finales):
1. Preguntate: **¿qué parte de la lista necesita mirar la función para dar su resultado?**
2. ¿Existe un punto donde **puede cortar** sin ver el resto?
3. Armá la respuesta con ese razonamiento.

| La función… | Con lista infinita |
|---|---|
| `head`, `take n`, `takeWhile`, `!!` | Termina (solo mira un prefijo) |
| `any p` | Termina **si existe** un elemento que cumple `p` (si no existe, no termina) |
| `all p` | Termina **si existe** un elemento que **no** cumple (el primero que falla corta); si todos cumplen, no termina |
| `a && b`, `a \|\| b` | **No estrictos** en el 2º argumento: `False && _ = False`, `True \|\| _ = True` → cortocircuito |
| `foldr` con función que puede cortar | Puede terminar |
| `foldl`, `length`, `sum`, `reverse`, `last`, `maximum` | **No termina** (necesita el final) |
| `head . filter p` | Termina **si existe** algún elemento que cumple `p` |

**Resultados posibles** (razonamiento del TP, 3.3): una función como "¿todos los pasos suben?" sobre una lista infinita **puede dar `False`** (se encuentra un paso que no sube y el `&&` corta), pero **no puede dar `True`**: `True` exigiría comprobar **todos** los elementos y la lista no termina → divergiría.

**Definición recursiva de lista infinita**: `soloVacias = temporadaVacia : soloVacias` es válido porque no se construye al definirla, sino a medida que se pide el siguiente elemento.

### 2.11 Sistema de tipos (módulo 7)

**Inferencia de tipos.** Haskell deduce el tipo de cada expresión a partir de **las funciones que usa**. Para inferir a mano: mirás cada operación y anotás qué restricción impone a cada parámetro.

**Variables de tipo y polimorfismo paramétrico.**
- `id :: a -> a`: `a` es una **variable de tipo**: representa **cualquier tipo, sin restricción**. (Ojo: no es la misma `a` que una variable de valor.)
- **Polimorfismo paramétrico**: funciones que valen para **todos** los tipos y se definen **una sola vez** (`id`, `head :: [a] -> a`, `length :: [a] -> Int`, `fst :: (a,b) -> a`, `map`, `filter`, los `fold`). Funcionan igual porque **no necesitan saber nada** del elemento (`length` solo cuenta, no mira los valores).
- En `fst :: (a, b) -> a`, `a` y `b` son variables **distintas**: la tupla puede tener elementos de tipos diferentes (pero pueden coincidir).

**Typeclasses y polimorfismo ad-hoc.**
- **Problema**: `(+)` no puede ser `a -> a -> a` (no tiene sentido sumar `True + False` ni funciones). Hace falta una **restricción**.
- **Typeclass**: agrupa **tipos con características comunes** y define una **interfaz** (operaciones que todo tipo del grupo debe implementar), con posibles **métodos default**. La restricción va antes del `=>`:
```haskell
(+)  :: Num a => a -> a -> a      -- solo tipos numéricos
(>)  :: Ord a => a -> a -> Bool   -- solo tipos ordenables
(==) :: Eq  a => a -> a -> Bool   -- solo tipos comparables por igualdad
```
- **Polimorfismo ad-hoc**: funciones que valen para **varios tipos pero no todos** (los de un typeclass), y que **se comportan distinto según el tipo** (la suma de `Int` no es la de `Float`).

| | Paramétrico | Ad-hoc |
|---|---|---|
| Restricción | Ninguna (`a`) | Typeclass (`Num a`, `Ord a`, `Eq a`) |
| Ejemplo | `id :: a -> a` | `(+) :: Num a => a -> a -> a` |
| Aplica a | **Cualquier** tipo | **Solo** los tipos que son instancia |

- Un tipo puede pertenecer a **muchas** typeclasses (`Int` es `Num`, `Ord` y `Eq`). Un typeclass **no es un tipo**: es un contrato; no se puede usar como tipo de un campo.
- **`Ord` especializa a `Eq`**: para ordenar dos valores primero tienen que poder compararse por igualdad; todo tipo `Ord` debe ser también `Eq`.
- **Funciones no son `Eq`, `Ord` ni `Show`**: `last == head`, `last > head`, o imprimir `map (+1)` dan error. Por eso un `data` con un campo función no puede derivar `Show` ni `Eq` (hay que importar `Text.Show.Functions` o escribir la instancia).

**`deriving` vs `instance`.** `deriving (Eq, Ord, Show)` genera las instancias **automáticamente** (para `Ord`, siguiendo el orden de declaración de los constructores / de los campos). Si ese comportamiento no sirve, se escribe `instance Ord Persona where (>) a b = edad a > edad b`. Se cuida que `Eq` y `Ord` sean **coherentes** entre sí. **Definición mínima**: lo mínimo que hay que implementar (de `Eq` alcanza con `==` *o* `/=`; el otro sale del método default).

**Método para inferir el tipo de una expresión** (se pide siempre):
1. Identificá cuántos parámetros tiene (explícitos + los implícitos de una composición final).
2. Para cada uno, mirá **cómo se usa**: ¿se aplica como función? (entonces es `x -> y`). ¿Se suma? (`Num`). ¿Se compara con `>`? (`Ord`). ¿Con `==`? (`Eq`). ¿Es lista? (`[a]`).
3. Unificá: si dos parámetros se combinan (se suman, se comparan, son el mismo elemento), **tienen el mismo tipo**.
4. Mirá qué **devuelve** (último paso de la composición, guardas, caso base).
5. Escribí el tipo con las **restricciones** antes del `=>`.

*Ejemplo propio, paso a paso:* `g f xs = filter ((> 10) . f) xs`
- `filter` recibe un predicado `b -> Bool` y una lista `[b]`.
- El predicado es `(> 10) . f`: `f` produce algo que se compara con `> 10` → ese resultado es `Ord` y `Num`; llamémoslo `c`. Entonces `f :: b -> c`.
- `xs :: [b]`; devuelve `[b]`.
- Tipo final: `g :: (Ord c, Num c) => (b -> c) -> [b] -> [b]`.

### 2.12 Cómo aparece todo esto en el TP (videojuegos) y en los finales

El diseño del TP sirve como ejemplo de **qué conceptos nombrar y dónde**:
- `type Evento = Videojuego -> Videojuego` y `type Criterio = Videojuego -> Number`: **funciones como datos** (type synonyms de tipos función).
- `aplicarEventos = foldl (\acum evento -> evento acum) juego eventos`: **orden superior** (`foldl` recibe una lambda) + **estado como acumulador** (reemplaza un `for` mutable).
- `mejoroSegun criterio evento juego = criterio (evento juego) > criterio juego`: **orden superior** (`criterio` es parámetro) y composición aplicada a mano.
- `aplicarEventosQue comparacion criterio temporada juego = aplicarEventos (filter cumple ...) juego where cumple evento = ...`: la **abstracción central**. Concentra: orden superior (recibe `comparacion` y `criterio`), `filter` (recibe `cumple`), **clausura** (`cumple` usa `comparacion`, `criterio` y `juego` sin recibirlos como parámetros) y **aplicación parcial** (los tres usos fijan solo dos argumentos).
- `soloEventosQueMejoranPrecio = aplicarEventosQue (>) precioBase`: sin parámetros explícitos → **aplicación parcial pura** (y eta reduction).
- La recursión con pattern matching (`impactosAscendentes`) para la parte "solo recursividad", con **estado acumulado** (`siguiente = aplicarTemporada t juego` se pasa en la llamada).
- Las listas infinitas (`map parchear [1..]`, `soloVacias`) + `&&`: ejemplo de **lazy evaluation y cortocircuito**.

**Qué te piden en el final (los 6 enunciados de 2026), y cómo responder:**

| Consigna | Cómo responder |
|---|---|
| "Inferí / explicá el tipo de `f`" | Método de 2.11; escribí el tipo final con restricciones y una línea de justificación por parámetro |
| "Definí el tipo `X` en base al modelo" | Mirá **cómo se usa** (¿se aplica a una lista? ¿devuelve algo del mismo tipo?). Si es una función, es un `type` de función |
| "¿Qué conceptos se aplican? ¿dónde? ¿para qué?" | Por cada concepto: **nombre + línea concreta + para qué sirve**. Conceptos: orden superior, composición, aplicación parcial, currificación, pattern matching, guardas, lambdas, `where`/clausura, recursividad, listas por comprensión, lazy evaluation, **división en subtareas** (funciones chicas con una responsabilidad) |
| "Reescribí para que aparezcan los conceptos que faltan" | Extraé el predicado grande a una función con nombre (subtareas), componé/aplicá parcialmente en vez de lambda, pasá lo que varía como parámetro |
| "¿Se puede evaluar con lista infinita?" | Método de 2.10 (qué mira la función, ¿puede cortar?) |
| "¿Más declarativa? ¿más expresiva?" | Respondé por separado (2.0): declarativa = menos *cómo* (sin recorrido ni acumulador explícito); expresiva = más clara por nombres/estructura |
| "¿Es de orden superior? ¿usa aplicación parcial?" | Mostrá **la parte del código** (qué función recibe otra función; qué función se aplicó con menos argumentos) |
| "Mejorá esta función" | Buscar: guarda que devuelve `True`/`False`, lambda innecesaria, recursión que es un `filter`/`map`/`fold`, repetición de lógica, parámetro que se puede sacar (eta reduction) |

### 2.13 Trampas V/F en Funcional (con el razonamiento de cada una)
- **"En Haskell se puede modificar una variable."** Falso: no hay asignación destructiva; una "modificación" es un valor nuevo. (2.1)
- **"foldl y foldr dan siempre lo mismo."** Falso: coinciden si la operación es asociativa y la lista finita; difieren con operaciones no asociativas (`/`) y, sobre todo, en terminación con listas infinitas. (2.8)
- **"foldr es peor porque no es recursivo a la cola."** Parcial: en memoria sí (Stack Overflow en listas enormes), pero es el único de los dos que puede terminar con listas infinitas. (2.8)
- **"Usar guardas siempre es declarativo."** Falso: guardas que devuelven `True`/`False` son un mal uso. (2.3)
- **"Toda función con dos parámetros recibe dos argumentos a la vez."** Falso: está currificada; recibe uno y devuelve una función. (2.5)
- **"Una lambda siempre es mejor que una función con nombre."** Falso: si la lógica tiene nombre claro o se reutiliza, función con nombre. (2.9)
- **"La composición `f . g` aplica primero `f`."** Falso: aplica primero `g`; el dominio de `f` debe ser la imagen de `g`. (2.5)
- **"`type` crea un tipo nuevo."** Falso: es un alias. `data` crea un tipo nuevo. (2.4)
- **"`any` siempre termina con listas infinitas."** Falso: termina solo si existe un elemento que cumple. (2.10)
- **"El polimorfismo paramétrico y el ad-hoc son lo mismo."** Falso: el paramétrico no restringe el tipo; el ad-hoc se restringe a una typeclass y el comportamiento depende del tipo. (2.11)
- **"Una función puede tener `Show` automáticamente."** Falso: las funciones no son instancia de `Show`, `Eq` ni `Ord`. (2.11)
- **"La evaluación diferida existe también en C/Java."** Falso: no es posible libremente por el efecto colateral. (2.10)

---

## 3. LÓGICO (Prolog)

> **Cómo leer esta sección**: igual que Funcional: (1) **qué es**, (2) **por qué existe / razonamiento**, (3) **ejemplo explicado**, (4) **cómo aparece en el examen / trampas**. Armada sobre tus clases 12 a 17 (incluye PlUnit) y el TP del roster de MMA.

### 3.0 La idea de fondo: programar sin algoritmo

**Qué es.** En el paradigma lógico **no escribís un algoritmo**: escribís **conocimiento** (definiciones, el *qué*) y un **motor de inferencia** se encarga de resolver las consultas. Declarás relaciones entre individuos y delegás en el motor la construcción del "cómo".

**Comparación con los otros dos paradigmas (para preguntas transversales):**
- *Imperativo*: secuencia de pasos + variables mutables que se pisan.
- *Funcional*: funciones como expresiones, estado **inmutable**; un programa **devuelve** un valor.
- *Lógico*: **relaciones** que se **verifican**. Una consulta **no "devuelve" nada**: se satisface o no, y a lo sumo permite **encontrar los individuos** que la satisfacen. Por eso conviene evitar frases como "la función devuelve X".

**Declaratividad en lógico**: la **secuencia pierde importancia** (no hay `if`, `while` en la base de conocimiento, solo hechos y reglas) y se delega el algoritmo al motor. Agregar más hechos/reglas puede producir más soluciones para consultas ya existentes sin tocar nada más.

### 3.1 Base de conocimiento: hechos, reglas, individuos, predicados

- **Individuo**: cualquier "cosa" del universo (`ravioles`, `juan`, `5`). Los **simples** son átomos o números; los **compuestos** (functores y listas) tienen partes (3.7).
- **Predicado**: expresa una propiedad o relación entre individuos. **Monádico** (aridad 1): característica de un individuo (`pastas(ravioles)`). **Poliádico** (aridad > 1): **relación** entre individuos (`come(juan, ravioles)`). Se identifica por **nombre/aridad**.
- **Hecho**: afirmación **axiomática** (verdadera por estar en la base). Cada hecho es una **cláusula**.
- **Regla (cláusula de Horn)**: `consecuente :- antecedente(s).` Si se cumplen **todos** los antecedentes, se cumple el consecuente. En lógica se escribe `p ⇒ q`; en Prolog va **al revés** (`q :- p.`).
```prolog
mortal(Persona) :- humano(Persona).    % si es humano, es mortal
humano(socrates).
```
  - **La variable debe ser la misma** a ambos lados (`Persona`): así Prolog conecta los individuos.
  - **No se escribe `mortal(socrates)` como hecho**: se puede **inferir**. Regla de oro: **si lo puedo deducir, es una regla; escribirlo como hecho es redundancia** (y riesgo de inconsistencia: si cambia la base de la que se deduce, hay que acordarse de corregir el hecho a mano).
- **Por extensión vs por comprensión**:
  - **Extensión**: enumerar todos los casos con **hechos** (`animal(tigre). animal(oso).`). Incómodo o inviable para conjuntos grandes/infinitos, y no aporta más información que la que se escribió.
  - **Comprensión**: describir el conjunto con una **regla/condición** (`a(X) :- X > 2, X < 6.`).

*Ejemplo del TP (por qué `luchador/1` es hecho y no regla):* si se dedujera de `entrena/2`, **Fede** (que no entrena nada) **no existiría** como individuo en las consultas, aunque el enunciado dice que forma parte del roster. Ese conocimiento **no se deduce de ningún otro hecho**, así que **debe estar escrito**. Se acepta una redundancia mínima a propósito. *Idea:* un individuo existe en el universo solo si aparece en algún hecho.

### 3.2 Consultas, variables y unificación

- **Consulta individual**: todos los argumentos **instanciados** (individuos concretos) → `true`/`false`.
- **Consulta existencial**: al menos un argumento es una **variable libre** (mayúscula) → "¿cuáles son los individuos que satisfacen esto?". El motor va dando soluciones de a una (`;` pide la siguiente) y al final `false`.
- **Variable anónima `_`**: cuando solo importa **si existe alguno**, no cuál. Cada `_` es **independiente** de las otras.
- **Instanciado vs libre**: un argumento está **ligado** si ya tiene un valor al llegar a ese punto.
- **Unificación**: lo que pasa cuando `mortal(Persona)` da `Persona = socrates` **no es asignación**: es **encontrar valores que hagan verdadera la relación**. Dos términos **unifican** si tienen el mismo functor y aridad y sus argumentos unifican uno a uno. Por eso `X = X + 1` no "incrementa": es una **condición contradictoria** que nunca se cumple.
- **Backtracking**: el motor prueba una alternativa, "marca" la bifurcación y, si falla o si se piden más soluciones, **vuelve atrás** y prueba otra (como un laberinto con marcas en las bifurcaciones). Esto es el **no determinismo**: un predicado puede tener **varias soluciones**.

### 3.3 Universo cerrado (y por qué no escribimos hechos negativos)

- **Universo abierto**: hay tres estados: verdadero, falso y **desconocido**.
- **Universo cerrado**: **todo lo que no se puede probar es falso**. **Prolog trabaja así.**
- **Consecuencias que aparecen una y otra vez:**
  1. **No se escriben hechos negativos** ("el asado no es una pasta"): simplemente no se escriben.
  2. **La ausencia de información *es* información**: `entrena(fede, _)` falla solo; no hay que inventar `entrena(fede, ninguna)`, que crearía un individuo inexistente y ensuciaría otras consultas.
  3. `mortal(deadpool)` da `false` porque `humano(deadpool)` no está en la base.
  4. Es lo que da sentido a `not/1` (negación **por falla**): "no se puede probar".
  5. Cuidado: la comparación `\=` contra una variable **libre** siempre falla (no se puede probar que algo sea distinto de una incógnita) → y eso rompe `not`.

### 3.4 AND, OR, no determinismo y soluciones repetidas

- **AND**: coma **dentro de una regla**. `afortunado(P) :- docente(P), viveEn(P, lanus).` Primero se liga `P` con cada docente; para cada uno se prueba `viveEn`.
- **OR**: **dos cláusulas** del mismo predicado (el "o" del castellano es un OR lógico):
```prolog
afortunado(P) :- docente(P).
afortunado(P) :- viveEn(P, lanus).
```
- **Soluciones repetidas con OR**: si alguien cumple **las dos ramas** (docente *y* vive en Lanús), aparece **dos veces**. Es esperable; se evita con `distinct/2` o rediseñando. *(Qué NO hacer: taparlo con `findall + sort` sin pensar.)*
- **Acoplamiento**: `afortunado/1` **depende** de `docente/1` y `viveEn/2`; si cambian, puede impactar.
- **Orden de las cláusulas/condiciones**: no cambia el **significado lógico** (`p ∧ q ≡ q ∧ p`) pero **sí** el **orden de las soluciones**, la **terminación** (3.9) y el funcionamiento de `not`/`is`/comparaciones (necesitan variables ligadas).

### 3.5 Números: `=`, `is/2` y comparaciones

- **`=` compara/unifica expresiones, no las evalúa**:
```prolog
?- 5 = 2 + 3.        % false  (5 no es la MISMA expresión que 2+3)
?- 2 + 3 = 2 + 3.    % true
```
  Es como comparar **dos recetas** en vez de los platos que resultan.
- **`is/2` fuerza la evaluación**: `Z is 2 * 2.` → `Z = 4`. La parte **derecha** debe estar **completamente ligada**.
```prolog
siguiente(Valor, Siguiente) :- Siguiente is Valor + 1.
?- siguiente(4, N).   % N = 5
?- siguiente(N, 4).   % ERROR: Arguments are not sufficiently instantiated
```
- **No inversible**: `is/2`, las **comparaciones** (`>`, `<`, `>=`, `=<`) y las **operaciones aritméticas** necesitan valores instanciados; Prolog **no puede enumerar un universo infinito** de números. `Numero > 3.2` con `Numero` libre da error.
- **Por qué importa para el diseño:** esto es lo que obliga a usar **predicados generadores** (3.6).

### 3.6 Inversibilidad y predicado generador (el concepto más preguntado)

**Inversibilidad — qué es.** Un predicado es **inversible** respecto de un argumento si se lo puede consultar **dejando ese argumento libre** y devuelve resultados correctos. Los **hechos** son **totalmente inversibles** (el universo es finito y conocido). Es una **ventaja frente al funcional**: en Haskell habría que escribir **una función distinta** para cada "dirección" de la consulta; en Prolog alcanza **una sola relación**.

**Cuándo se pierde.** Con `is/2`, comparaciones, aritmética, `not/1`, `forall/2` y `member/length` con la lista libre: necesitan la variable **ya ligada**.

**Predicado generador — qué es.** Un hecho (o predicado ya inversible) que se escribe **antes** para **acotar el universo** de una variable y que llegue **ligada** a la parte no inversible. *"Marcarle la cancha"* a Prolog.
```prolog
outsider(Persona) :-
    programa(Persona, _),                      % generador: acota el universo de personas
    not(programa(Persona, javascript)).        % Persona llega LIGADA
```
**Por qué hace falta (el razonamiento):** `not` solo puede decir "no se puede probar"; para dar **todos** los individuos que **no** cumplen algo, primero tiene que saber **de qué universo** hay que elegirlos. Por universo cerrado no puede inferir "todo lo que no cumple" sin conocer el universo completo.

**Cómo responder "analizá la inversibilidad de X":**
1. Decí **respecto de qué argumento** se pierde.
2. Explicá **por qué**: *"la variable no está ligada al llegar al `forall`/`not`/`is`"*.
3. Agregá el **generador antes** (si no existe uno, **definilo**: por extensión `persona(bart).` o por comprensión `persona(P) :- padre(P, _).`).
4. Mostrá una **consulta existencial** con el resultado esperado.

*Matiz de diseño (en `findall`):* **la forma de generar cambia el resultado**: con `persona(Padre)` como generador `cantidadDeHijos(bart, N)` da `0`; con `padre(Padre, _)` da `false` (bart ni entra en el universo). Es una **decisión de diseño**; un `0` se considera más "saludable" que un `false`.

### 3.7 Individuos compuestos: listas y functores

**Listas.** `[]`, `[H|T]`, `[a, b, c]`. Pattern matching `[X|Xs]` (cabeza y cola; la cola es **siempre una lista**). Predicados útiles: `length/2`, `member/2`, `append/3`, `nth0/3`, `nth1/3`, `last/2`, `reverse/2`, `sumlist/2`, `max_list/2`.
- **No son inversibles todos sus argumentos**: `length(L, 3)` con `L` libre o `member(6, Lista)` con `Lista` libre no tienen un universo acotable.
- **`member/2` es inversible en el primer argumento** (con la lista ligada devuelve cada elemento).

**Functores — qué son.** Un **término compuesto**: un nombre + argumentos (`piso(triangulo, guardia)`). Se identifica por **functor/aridad** (`piso/2`).
- **NO es un predicado**: no se consulta, no es verdadero ni falso; es un **dato** (individuo compuesto). Lo único que los distingue de un predicado es **la posición**: lo de afuera se demuestra, lo de adentro es información.
- **NO es una función**: no calcula ni devuelve nada, **agrupa** información que va junta.
- **Mismo nombre, dos roles**: `disciplina(jiuJitsu, piso)` (átomo `piso/0`) vs `sabe(mora, piso(triangulo, guardia))` (functor `piso/2`). Prolog no se confunde, los distingue por aridad.

**Para qué sirven (razonamiento del TP):**
1. **Filtrado gratis por unificación**: `sabe(Quien, golpe(_, cabeza))` solo unifica con técnicas de golpe a la cabeza; lo hace el motor, no lo programás.
2. **Polimorfismo** (paraguas): un único `sabe/2` consultable para los tres tipos de técnica (`sabe(mora, Tecnica)` da todas), y el **pattern matching distingue el tipo solo cuando hace falta**. Con predicados separados (`piso/3`, `golpe/3`, `lance/3`) harían falta tres consultas y juntar listas → **más indirección**.
3. **Mantener junta la identidad**: *el nombre solo no identifica la técnica* (la patada a la cabeza no es la patada a la pierna). Si separás el nombre del criterio en dos predicados, **perdés información** (`patada` aparecería con cabeza **y** pierna para Vale).

> **Frase modelo**: *el functor mantiene junta la información que identifica al individuo y a la vez deja un único predicado consultable de forma polimórfica.*

### 3.8 Predicados de orden superior: `not/1`, `forall/2`, `findall/3`

Un predicado de **orden superior** es uno que recibe **una consulta** como argumento (no solo individuos). Los tres importantes son `not/1`, `forall/2` y `findall/3`.

#### `not/1` — negación por falla
**Qué es.** `not(Consulta)` se cumple si **no se puede probar** la consulta. Es la negación lógica bajo **universo cerrado**.

**Reglas que hay que dominar:**
1. **Solo es confiable con las variables ya ligadas** (necesita **generador antes**; ver 3.6). Con la variable libre no pregunta "¿este individuo no lo cumple?" sino "¿**alguien** lo cumple?", y si alguien lo cumple, `not` falla **para todos**.
2. **Los `not` van al final** de la regla, después de los generadores y condiciones positivas.
3. **Aridad 1**: para negar una conjunción hay que **agrupar** con paréntesis dobles: `not((p(X), q(X)))`. `not(p, q)` da error (`not/2` no existe).
4. **Qué va adentro y qué afuera** importa. Ejemplo de "persona imprescindible" (programa en un lenguaje que nadie más programa):
```prolog
personaImprescindible(Persona) :-
    programa(Persona, Lenguaje),                                      % generador (liga Persona y Lenguaje)
    not((programa(OtraPersona, Lenguaje), Persona \= OtraPersona)).   % "no existe otra persona distinta que..."
```
   Si la comparación `Persona \= OtraPersona` quedara **afuera** del `not`, compararía contra una variable libre → **siempre falla** → el `not` que la rodea siempre se cumple → **todas** las personas parecen imprescindibles. *La comparación va **dentro** del `not`, junto con la consulta que se niega.*
5. **"Ninguno" no se escribe directo**: se define el predicado en positivo ("existe alguno") y se lo niega desde afuera.
6. **Máximo/mínimo sin listas** (patrón clásico de la cursada): "X es el más difícil si **no existe otro** más difícil".
```prolog
lenguajeMasDificil(L) :-
    tiempoAprendizaje(L, T),
    not((tiempoAprendizaje(Otro, OtroT), Otro \= L, OtroT > T)).
```
   Si hay **empate**, devuelve **ambos**: en lógico trabajamos con **relaciones, no funciones**, y una relación puede tener varias soluciones válidas a la vez.

#### `forall/2` — cuantificación universal
**Qué es.** `forall(Condicion, Consecuencia)`: "**para todos** los casos que cumplen `Condicion`, se cumple `Consecuencia`" (`∀x / p(x) ⇒ q(x)`). El **primer** argumento genera el universo; el **segundo** es lo que debe cumplirse para todos.

*Ejemplo explicado:* "un alumno terminó un año si aprobó **todas** las materias de ese año".
```prolog
terminoAnio(Alumno, Anio) :-
    alumno(Alumno), anio(Anio),                                   % generadores de los "parámetros"
    forall(materia(Materia, Anio), aprobo(Alumno, Materia)).      % Materia queda LIBRE (es lo que cuantifica)
```
- **Universo = `materia(Materia, Anio)`**, **condición = `aprobo`**. Invertirlos cambia el significado ("todas las que aprobó son de ese año" ≠ "aprobó todas las de ese año").
- **`Alumno` y `Anio` llegan ligados** antes del `forall` (son parámetros del requerimiento). **`Materia` debe quedar libre** dentro del `forall`.
- **`forall` no liga variables hacia afuera**: sirve para **verificar**, no para generar.

**Por qué hace falta generador (razonamiento):** sin ligar `Alumno`, `forall` pregunta "para toda materia de 2º, **existe algún alumno** que la aprobó", que es otra cosa.

**Verdad vacía (muy preguntada).** `terminoAnio(nicolas, 5)` da `true` si no hay generador de `Anio`: no existen materias de 5º año, la `Condicion` es **falsa para todos**, y por la tabla de verdad de `p ⇒ q` (con `p` falso la implicación es **verdadera**) el `forall` se cumple **sin nada que revisar**.

| p | q | p ⇒ q |
|---|---|---|
| V | V | V |
| V | F | F |
| F | V | V |
| F | F | **V** |

Consecuencias típicas (ejemplos propios y del TP): *"todos los jugadores del equipo están lesionados"* es **verdadero** para un equipo **sin jugadores**; *"todas las materias del año están aprobadas"* es **verdadero** para un año **sin materias**; *"todas las técnicas de Fede son contundentes"* es verdadero porque Fede **no sabe ninguna**. Se arregla agregando un generador que **obligue a que el individuo exista** (`anio(Anio)`, `luchador(L)`) o, si la lectura del enunciado lo exige, una condición que pida al menos un caso (`sabe(L, _)`; ojo: puede reintroducir repetidos).

**"Pasarse de rosca"**: si además generás `Materia` **antes** del `forall` (`materia(Materia, Anio), forall(materia(Materia, Anio), ...)`), el `forall` se queda **sin variables libres**: el universo pasa a ser una sola materia concreta y equivale a decir "aprobó **alguna**", no "todas". Hay que dejar **exactamente** la variable que corresponde cuantificar libre, **ni una más**.

**Mal uso frecuente (TP):** `esTemible(L) :- luchador(L), sabe(L, T), esContundente(T).` **no** dice "todas son contundentes": dice "**sabe alguna** contundente" y además repite a L por cada técnica. *Un objetivo se satisface una vez por cada forma de demostrarlo: nunca "mira todas juntas".* Para "todas" hace falta `forall`.

**Equivalencia `forall` ↔ `not`:**
```
∀x / p(x) ⇒ q(x)   ≡   ∄x / p(x) ∧ ¬q(x)
forall(C, A)       ≡   not((C, not(A)))
```
"Para todo x que cumple p, cumple q" = "no existe ningún x que cumpla p y no cumpla q". **Se cumple lógicamente igual**, pero en la práctica:
- Si el requerimiento es **"para todos... se cumple"** → `forall` (más legible).
- Si es naturalmente una **negación directa** ("a nadie que lo programa le gusta" → `not((programa(P,L), gusta(P,L)))`) → `not`.
- "**No todos**" (ecléctico) → `not(forall(...))` es mucho más legible que `not(not((..., not(...))))`.
- **Anidar `not`** casi siempre empeora la legibilidad (doble negación = *code smell*).

**"¿Se puede resolver sin `forall`?"** Sí, con la equivalencia: `not((Condicion, not(Consecuencia)))`, **ligando antes** con generador. Es lógicamente lo mismo, pero menos legible.

**"Al menos uno de cada uno" vs "todos":** *todos los ingredientes de la receta están en la alacena* → `forall(ingrediente(R, I), tiene(A, I))`; *para cada materia del año, el alumno aprobó **al menos un** final* → `forall(materia(M, Anio), (final(M, F), aprobo(Alumno, F)))` (la acción lleva su propio generador de `F`: existe alguno).

#### `findall/3` — juntar todas las soluciones en una lista
**Qué es.** `findall(Template, Consulta, Lista)`: junta en `Lista` **todos** los valores de `Template` para los que `Consulta` se cumple. **Nunca falla**: si no hay soluciones, `Lista = []`.

**Por qué existe.** Con consultas existenciales solo podés ver soluciones **de a una**; no podés **contar, sumar o comparar** el conjunto. `findall` convierte "varias soluciones" en **una lista** sobre la que sí se puede hacer eso.
```prolog
cantidadDeHijos(Padre, Cantidad) :-
    persona(Padre),                                    % generador: Padre llega LIGADO
    findall(Hijo, padre(Padre, Hijo), Hijos),
    length(Hijos, Cantidad).
```
**La trampa central — variable libre:** si `Padre` no llega ligado, la consulta interna tiene **ambas variables libres** y `findall` **junta todas las soluciones de toda la base** (mezcla resultados de personas distintas): `cantidadDeHijos(P, C)` daría `C = 5` (todos los pares padre-hijo) en vez de un valor por padre. **`findall` no tira error ni falla por variables libres de más** (a diferencia de `is/2` o las comparaciones): simplemente mezcla. Hay que **ligar con un generador antes**.

Otros puntos:
- La consulta puede ser **compuesta** (entre paréntesis, para no romper la aridad 3): `findall(H, (padre(P, H), varon(H)), Varones)`.
- El template puede ser un **individuo compuesto**: `findall(par(A, B), ..., L)`.
- **Variables libres de la consulta que no están en el template** mezclan soluciones en silencio: hay que **ligarlas antes** (generador).
- **`findall` colapsa soluciones repetidas en una sola** porque siempre se satisface **exactamente una vez** (útil para evitar duplicados al preguntar si la lista quedó vacía), aunque la lista tenga repetidos (y no es la forma elegante de evitar duplicados).

#### `distinct/2` — evitar soluciones repetidas
`distinct(Testigo, Objetivo)` deja pasar `Objetivo` **una sola vez por cada valor distinto de `Testigo`**. *El testigo debe ser aquello que **no querés que se repita en la respuesta*** (si el predicado devuelve luchadores, el testigo es el luchador; si usás otro, puede volver a duplicar cuando haya dos casos distintos). **Cuándo usarlo:** cuando hay no determinismo real que duplica la respuesta (por ejemplo, un luchador que entrena 3 disciplinas de parado y se demuestra 3 veces). **Cuándo no:** si con los datos reales no hay duplicación (un *choicepoint* **no es** una solución repetida): agregarlo es ruido.

> **Idea clave del TP:** *un objetivo **no devuelve `true`**: se satisface tantas veces como formas haya de demostrarlo.* Por eso un predicado puede devolver al mismo individuo **varias veces**. Se detecta **solo** probando en modo **inversible** (`findall(L, pred(L), Ls)`), nunca con una consulta puntual.

### 3.9 Recursividad

**Qué es.** Un predicado definido **en función de sí mismo**; se apoya en la **inducción** y necesita un **caso base** y un **caso recursivo**. Como en cualquier definición recursiva, el caso recursivo debe **acercarse** al base.
```prolog
ancestro(Ancestro, Persona) :- progenitor(Ancestro, Persona).             % caso base
ancestro(Ancestro, Persona) :-                                            % caso recursivo
    progenitor(Padre, Persona),
    ancestro(Ancestro, Padre).
```
(*Lectura:* "mis ancestros son mis padres, **y** los ancestros de mis padres" — ese "y" del castellano es un **OR lógico** → dos cláusulas.)

**El orden importa operacionalmente (muy preguntado).** Si escribís la llamada recursiva **primero** (`ancestro(Ancestro, Otra), progenitor(Otra, Persona)`), el programa **entra en loop infinito** aunque lógicamente `p ∧ q ≡ q ∧ p`. *Por qué:* Prolog resuelve **de izquierda a derecha**; si lo primero que intenta es volver a llamarse y todavía no ligó ninguna variable, cada llamada genera otra sin que nada pueda **fallar y cortar**. En cambio con `progenitor/2` **antes** (un hecho, finito), la búsqueda de progenitores **se agota**, falla y **nunca se hace la llamada recursiva** en ese camino → converge.

**Dos formas de garantizar que una recursión termina:**
1. Que **antes** de la llamada recursiva haya un objetivo **finito que eventualmente falle** (como `progenitor/2` en `ancestro`).
2. Que **cada llamada reciba una versión estructuralmente más chica** del dato (la cola de la lista en `member/2`), hasta llegar a algo que no matchea (la lista vacía) y se **corta**.

**Caso base implícito**: en recursiones sobre listas no hace falta escribir caso para `[]` si ninguna cláusula matchea: por universo cerrado el predicado **falla** (eso también corta la recursión).

**Inversibilidad de los recursivos**: `ancestro/2` es inversible en ambos argumentos porque se apoya en hechos. `member/2` es inversible en el elemento (no en la lista).
**`is/2` en recursivos**: el orden también importa (`is` necesita la parte derecha ligada). Ejemplo: en `enesimo/3` hay que hacer el `is` **después** de que la llamada recursiva haya ligado el valor.

### 3.10 Diseño en Prolog

- **Diseñar** = definir **componentes** (predicados e individuos), qué **responsabilidad** tiene cada uno y qué **relaciones** hay.
- **Predicados individuales vs lista ("arista")**: `jugoCon(pablo, rasti). jugoCon(pablo, bloques).` vs `jugoCon(pablo, [rasti, bloques])`. Si el **orden importa** → lista; si no, o no se sabe, **predicados individuales** (más simples de consultar y combinar). Heurística: *entre dos alternativas sin ventaja clara, elegir la más simple.*
- **Functores vs predicados separados**: functores ⇒ un predicado "paraguas" (`tiene/2`) consultable **polimórficamente** con pattern matching; predicados separados ⇒ más **indirección** (consultar cada uno y combinar).
- **Normalización**: usar un **identificador unívoco** (en vez de escribir la misma ciudad de tres formas) evita redundancia e inconsistencias, a costa de mantener la tabla de identificadores.
- **Hechos vs reglas**: hecho = conocimiento que **no se deduce de nada**; regla = todo lo que se puede inferir. Guardar como hecho algo deducible es **redundancia** → **inconsistencias** (si Mora asciende de cinturón y el hecho del judo queda escrito a mano, la base se contradice; con la regla, se recalcula sola). Ejemplo TP: separar `cinturonObtenido/3` (lo que otorgó la disciplina; hechos) de `cinturon/3` (lo que se reconoce, con equivalencias; reglas).
- **Dato repetido en cada hecho** (como el tipo de disciplina en `entrena/3`): ponerlo **una sola vez** en `disciplina/2` evita la inconsistencia.
- **Acoplamiento**: grado en que los componentes **se conocen**. Un acoplamiento es **adecuado** cuando un cambio **se propaga solo hasta donde tiene sentido**. Ejemplo: si `nota/3` pasa a guardar una **lista** de notas, hay que tocar `aprobo/2` pero **no** `terminoAnio/2` (que sigue trabajando con los mismos individuos). *Medir cuán lejos se propaga un cambio es una forma concreta de evaluar el acoplamiento.* En `ciudadInteresante` con `copada/1` polimórfico, agregar un tipo nuevo de lugar solo requiere **una cláusula nueva de `copada/1`**: es **bajo acoplamiento**.

### 3.11 Code smells (el catálogo de la cursada)

**Code smell**: señal de que una solución, aunque funcione, se debería mejorar; **refactorizar** = mejorarla **sin cambiar el comportamiento**.

| Smell | Qué está mal (razonamiento) | Refactor |
|---|---|---|
| **`findall` + `length > 0`** | Armás una lista entera solo para ver si no está vacía; la consulta existencial ya verifica existencia | `algunPrepara(T) :- prepara(_, T).` |
| **`findall` + `length == 0`** | Mismo problema para "nadie" | `not(prepara(_, T))` (con generador de `T` antes) |
| **`findall` + `member`** | Son **operaciones inversas** (una arma listas, la otra las desarma): encadenarlas casi siempre sobra | Consulta existencial directa (`quienPrepara(T, B) :- prepara(B, T).`) |
| **`findall` + `forall`/`member`** para comparar dos conjuntos | Armás dos listas para algo que `forall` hace directo | `forall(prepara(B, T), ganaBien(B))` |
| **Doble negación** `not((p, not(q)))` | Difícil de leer | `forall(p, q)` |
| **Duplicidad** (el mismo `findall + length` repetido por tipo de lugar) | Cada tipo nuevo obliga a agregar otro bloque | Trabajar **polimórficamente** (`copada/1` con una cláusula por tipo) |
| **Truco algorítmico en vez de regla lógica** ("hijo único" = `length(Hijos, 1)`) | Contar cuando alcanza con una regla | "No existe otro hijo distinto del mismo padre": `not((padre(P, H2), H \= H2))` |
| **Lazy predicate** | Un predicado que solo renombra a otro, **sin agregar valor** | Eliminar uno de los dos |
| **Incógnita innecesaria** (`numero(joaquin, N) :- N is 8.`) | Variable que no aporta | `numero(joaquin, 8).` |
| **Falta de expresividad** | Renombrar variables no alcanza si la **regla de negocio queda escondida** en un predicado auxiliar con nombre vago (`cumpleCond`) | Nombres/conceptos del **dominio** que reflejen la regla |
| **Hardcoding en el nombre** (`contieneCarne/1`, `contieneHuevo/1`) | Los individuos quedaron escondidos en el **nombre** del predicado; extender obliga a escribir uno nuevo | **Parametrizar**: `contiene(Ingrediente, Elemento)` y una **abstracción de negocio** nombrada (`aptoParaVegano/1`, `elementoIndeseadoParaVegano/1`) |
| **Generalizar de más** ("pasarse de rosca") | Abstraer sin necesidad concreta | Ir por metas cumplibles |

**Excepción:** `findall` + `member` **sí** puede ser necesario/legítimo si el dominio ya es una lista (`incluido(A, B) :- forall(member(X, A), member(X, B)).`) o dentro de un predicado recursivo (permutaciones).

### 3.12 Testing con PlUnit

**Qué es y para qué sirve.** Framework de **testing unitario** de SWI-Prolog. Se pasa a pensar en **clases de equivalencia**: elegís **cualquier representante** de la clase ("persona que gana buen sueldo"), **no** centrás el test en el individuo concreto.
```prolog
:- begin_tests(trabajo).
test("persona que gana un buen sueldo") :- ganaBuenSueldo(electra).               % individual: debe dar true
test("persona que no gana buen sueldo", fail) :- ganaBuenSueldo(odin).            % debe FALLAR
test("curso por transitividad", nondet) :- cursa(mary, operativos, adriano).      % acepta choicepoints
test("quiénes ganan buen sueldo", set(Persona == [electra, loki])) :-             % inversibilidad: el CONJUNTO
    ganaBuenSueldo(Persona).
:- end_tests(trabajo).
```
| Opción | Qué hace | Detalles |
|---|---|---|
| `test(nombre)` | Espera que la consulta **se cumpla** | Si deja *choicepoint* avisa (**warning**: "succeeded with choicepoint") |
| **`nondet`** | Indica que **sabés** que es no determinístico (varios caminos: típico con OR) | Evita el warning |
| **`fail`** | El test pasa si la consulta **falla** | **Cuidado**: con `p, q` en un test `fail` se testea `¬(p ∧ q)` → alcanza con que falle **una** → posible falso positivo. Para que **cada** una falle: `not(p), not(q)` |
| **`set(Var == Lista)`** | Test de **inversibilidad**: el **conjunto exacto** de individuos | Una sola variable; **no importa el orden ni los duplicados**; **exhaustivo** (específico del lógico: la base es el universo completo) pero **frágil** (un nuevo individuo en la clase lo rompe) |
| `all(...)` / `true(...)` | **Desaconsejados** | `all` trabaja con **lista** (importa el orden); `true` exige determinismo y un solo valor |

**Consejos:** no se testean **hechos** (ya son ciertos) ni lo que **no existe** (por universo cerrado es falso); para predicados **no determinísticos** conviene ir a `set`; los tests **individuales** identifican rápido *qué clase* falló, los de **`set`** dan cobertura exhaustiva. Para detectar **soluciones repetidas** hay que testear **en modo inversible** (`findall` + comparar con lo esperado).

### 3.13 Cómo aparece todo esto en el final (los 6 enunciados de 2026) y cómo responder

| Consigna | Cómo responder |
|---|---|
| "¿Qué pasa con la consulta `p(x)`? Justificá conceptualmente" / cuadro (ideal vs código vs justificación) | Tres columnas: **qué debería** responder según el enunciado; **qué responde el código** (rastreá el `forall`: ¿qué universo genera? ¿hay casos? ¿hay generador?); **por qué** (verdad vacía, falta de generador, universo cerrado) |
| "Analizá la inversibilidad de `p/1` y corregilo" | Procedimiento de 3.6 (argumento, motivo, generador antes, consulta de ejemplo) |
| "¿Qué describe `p/1`? Dale un nombre expresivo" | Describí **en lenguaje del dominio** (qué relación representa), no el mecanismo. Nombre = relación: `esDestacado/1`, `aproboTodasLasMateriasDelAnio/2`. Variables con nombres de dominio (no `X`, `Algo`, `Otro`) |
| "¿Se puede resolver sin `forall`?" | Sí, con `not((C, not(A)))`; ligá antes con generador. Es lo mismo lógicamente (3.8) |
| "Verificá que X **nunca** hizo algo" / consulta con individuo que quizá no existe | Pensá si hay un **generador** que garantice que X **existe** como individuo; si la base no lo menciona, por **universo cerrado** no se puede distinguir "no existe" de "existe y no hizo nada". Justificá |
| "Detectá errores y corregí" | Revisá por línea: ¿qué variable está ligada acá? ¿falta generador? ¿`\=` con variable libre? ¿`findall` sin ligar? ¿`forall` vacuo? ¿resultados repetidos? ¿cuenta lo que dice contar? ¿`not` al final? ¿aridad? |
| "Comparar dos soluciones en declaratividad y expresividad" | **Declaratividad** = menos *cómo*: ¿arma listas intermedias? ¿hay contadores/`length`/`findall` innecesarios? **Expresividad** = ¿se entiende la regla con solo leerla (nombres, estructura)? Respondelas **por separado** y con la línea concreta |
| "Cambio de requerimiento: de *todos* a *al menos uno*" | Cuantificador (3.8): `forall` ↔ objetivo existencial; "uno de cada uno" = `forall` con generador adentro |
| V/F: "inversible", "declarativo", "usa polimorfismo" | **Inversible**: ¿todas las variables llegan ligadas a lo no inversible? **Declarativo**: ¿evita `findall`/`length`/contadores innecesarios? **Polimorfismo**: ¿distintos functores tratados por una misma consulta con pattern matching? |
| "¿Qué resultado da? (con functores, `findall`, `is`)" | Rastreá la consulta paso a paso: qué se liga, qué da cada `findall` (listas), y verificá si algún `is`/comparación recibe una variable libre (error) |

### 3.14 Trampas V/F en Lógico (con el razonamiento de cada una)
- **"`X = 2 + 3` da 5."** Falso: `=` unifica con la **estructura** `2+3`; para evaluar se usa `is`. (3.5)
- **"Un functor es un predicado."** Falso: es un **dato** (individuo compuesto); lo distingue la posición. (3.7)
- **"`not/1` es la negación lógica."** Parcial: es negación **por falla** (universo cerrado: "no se puede probar"). (3.3 y 3.8)
- **"`forall` con condición que nunca se cumple da falso."** Falso: **verdad vacía**, da verdadero. (3.8)
- **"`findall` falla si no hay soluciones."** Falso: da `[]`. (3.8)
- **"`findall` con variable libre da error."** Falso: **mezcla** resultados silenciosamente. (3.8)
- **"El orden de las condiciones no importa."** No cambia el significado lógico, pero sí **terminación**, **orden de soluciones** y el funcionamiento de `not`/`is`/comparaciones. (3.4 y 3.9)
- **"Un predicado que devuelve una vez true es determinístico."** Un objetivo se satisface **tantas veces como formas de demostrarlo**: puede dar el mismo individuo repetido. (3.8, `distinct`)
- **"Si un predicado no es inversible está mal."** No necesariamente: `is/2`, comparaciones, `esContundente` **no pueden** serlo; lo importante es **saber respecto de qué** y cómo se arregla (generador). (3.6)
- **"En lógico se puede definir el OR dentro de una regla con una coma."** Falso: la coma es **AND**; el OR son **dos cláusulas**. (3.4)
- **"`findall` + `member` está siempre mal."** Es un *smell* típico, pero tiene excepciones legítimas (dominio ya en lista, recursivos). (3.11)
- **"Los hechos negativos hay que declararlos."** Falso: por **universo cerrado** no se escriben. (3.3)

---

## 4. OBJETOS (Wollok)

> **Cómo leer esta sección**: igual que las anteriores: (1) **qué es**, (2) **por qué existe / razonamiento**, (3) **ejemplo explicado**, (4) **cómo aparece en el examen / trampas**. Armada sobre tus clases 21 a 27, el parcial modelo y los dos TPs.

### 4.0 La idea de fondo

**Qué es.** *"Un sistema es un conjunto de objetos que se envían mensajes para alcanzar un determinado objetivo."* Lo importante **no es cada objeto aislado** sino **la red de interacciones** entre ellos (principio holístico: el todo es más que la suma de las partes porque *las relaciones* dan vida al sistema).

**Qué es un objeto.** La **abstracción principal** del paradigma: una **simplificación** (modelo mental) de una entidad según lo que nos interesa resolver. Puede ser algo físico o conceptual (una deuda, un `String`). **Modelo ≠ realidad**: el `Cliente` del sistema no es el cliente físico, es una representación; por eso está bien que "sepa" su saldo o que el petrel "sepa" cuántos kilómetros voló, aunque en la realidad lo anote otro. *(Magritte: "esto no es una pipa".)*

**Por qué importa.** Todo el paradigma gira alrededor de separar **el qué** (mensaje, interfaz) **del cómo** (método, implementación). Eso permite abstracción, polimorfismo y bajo acoplamiento.

### 4.1 Mensaje, método, interfaz, abstracción y encapsulamiento

- **Interfaz**: el conjunto de **mensajes que un objeto entiende** (lo que le podés pedir). Es lo único que le importa a quien lo usa.
- **Mensaje**: la **orden** que un emisor le manda a un receptor. Es el **qué**. El emisor no sabe ni le importa cómo se resuelve.
- **Método**: el **código concreto** que ejecuta el receptor para responder. Es el **cómo**. **Mensaje ≠ método.**
- Para enviar un mensaje, A debe **conocer** a B (tener una **referencia**) y conocer su interfaz; **no** necesita saber cómo lo resuelve.
- **Abstracción — qué es y por qué:** quien envía el mensaje se concentra en **que** el receptor lo haga, no en **cómo**. *Por qué importa:* si dependiera de **cómo** vuela Pepita, quedaría **acoplado** a esa implementación y se rompería si Pepita cambia por dentro. Al no asumir nada sobre el "cómo", el código resiste los cambios internos.
- **Encapsulamiento — qué es:** el objeto **agrupa su propia funcionalidad**: sabe cómo hacer lo que se le pide y **no se lo cuenta a nadie**; solo responde. **Ojo con la definición de la cátedra:** encapsular **no es "ocultar para proteger"** (la implementación puede verse); es **simplificarle las cosas al cliente** (el que le envía mensajes).
- **Pregunta vs acción:**
| | Ejemplo | Qué importa |
|---|---|---|
| **Pregunta** | `pepita.energia()` | El **resultado** que devuelve |
| **Acción** | `pepita.volar(10)` | El **efecto colateral** sobre el objeto |
  *Por qué se separan (cohesión):* una pregunta no debería cambiar nada; una acción cambia estado. Mezclarlas (un método que devuelve algo **y** modifica) hace el código impredecible y difícil de testear.
- **Ambiente**: el lugar donde viven los objetos (VM/engine); para enviarse mensajes, **primero deben conocerse**.
- **Method lookup**: la estrategia para **encontrar el método** que corresponde a un mensaje. Se va ampliando con las clases (4.4) y la herencia (4.7).

### 4.2 Referencias, estado e identidad

- **Referencia**: la forma en que un objeto "conoce" a otro; una **variable** apunta a un objeto y tiene un nombre. **Un mismo objeto puede tener varios nombres** (`pepita` para mí, `ave` para otro) y apuntar al mismo objeto.
- **Estado**: el conjunto de **referencias** (atributos) de un objeto.
- **`var`** vs **`const`**: `var` se puede **reasignar**; `const` **no** (la referencia queda fija). **`const` no hace inmutable al objeto al que apunta**: una colección `const` puede cambiar su contenido (se agregan/quitan elementos); lo que no cambia es **a qué colección apunta**.
- **Relación bidireccional**: hace falta una referencia en cada sentido, y hay que **mantenerlas sincronizadas** (costo de diseño).
- **Referencias globales (wko usado directamente por nombre):** *no es buena práctica*: Juan queda **atado para siempre** a `firulais`; no hay forma de cambiar esa referencia dinámicamente. **Genera soluciones rígidas.** Es preferible tener una referencia propia (parámetro o atributo `var`/`const`).
- **Identidad**: cada objeto "sabe que es él mismo y ningún otro". Dos referencias son **idénticas** si apuntan **al mismo objeto**.
- **Compartir objetos**: un mismo objeto puede ser referenciado por varios (Juan y Tefi comparten a Firulais): cualquier cambio de estado se ve en ambos.

### 4.3 Polimorfismo (el concepto central del paradigma)

**Qué es.** Dos o más objetos **entienden el mismo mensaje** (cada uno con su propio método), de modo que **quien lo envía puede cambiar de objeto sin cambiar el envío del mensaje**.

**Condiciones (se preguntan en V/F):**
- Hacen falta **3 participantes**: el que **envía** el mensaje y **al menos dos receptores** que lo implementan cada uno a su manera.
- Es **en un contexto**: polimórficos **para ese observador y para ese mensaje**. No implica que se comporten igual en todo ni que tengan toda la interfaz en común (alcanza con **al menos un mensaje en común**; a `baigorria` no se le puede mandar `sueldo(29)` porque no lo define, y aun así es polimórfico con `galvan` para `sueldo()`).
- **No requiere herencia** ni interfaz declarada: el criterio es **comportamental** ("entender el mensaje"), no "pertenecer a una clase". Pueden ser wko, instancias de clases distintas u objetos anónimos.
- El método que se ejecuta se decide **en tiempo de ejecución**, según el **objeto real** que ocupe el lugar (por el **method lookup**), no por lo que dice el código en el punto de envío.

*Ejemplo explicado — empanadería:* `gimenez.pagarA(empleado)` hace `dinero = dinero - empleado.sueldo()`. No sabe si recibe a `galvan` (sueldo fijo) o a `baigorria` (cobra por empanada). El **mensaje** (`sueldo()`) es siempre el mismo; el **método** que corre depende del objeto. Si mañana aparece un tercer tipo de empleado, **`gimenez` no se toca**.

**Beneficios (para justificar):** **bajo acoplamiento** (aparecen nuevos objetos sin modificar al que los usa), **división de tareas** (una persona programa al que envía el mensaje, otras a los polimórficos), **eliminar `if` por tipo**, **extensibilidad** (abierto a extensión, cerrado a modificación).

**Trampa clásica ("polimorfismo" falso):** dos clases que casualmente entienden el mismo mensaje (por ejemplo `Libro.titulo()` y `Pelicula.titulo()`) pero **ningún objeto** les envía ese mensaje desde un mismo lugar, de forma intercambiable, **no son polimórficas en ningún contexto**.

**Cómo se ve la falta de polimorfismo:** un `if (tipo == "metodo") ... if (tipo == "improvisacion") ...` o un `if` por nombre (`cliente.nombre() == "ana"`) **es lo contrario del polimorfismo**: agregar un caso exige **modificar** código existente. La solución: **un objeto por caso** que entienda el mismo mensaje.

### 4.4 Wollok: objetos básicos, bloques, colecciones

**Objetos básicos inmutables:** números, booleanos, strings, fechas. `2 + 3` no "cambia" al 2: el 5 es otro objeto.

**Bloques (lambdas).** `{ x => x * 2 }` es un **objeto bloque**: se puede guardar en una referencia, pasar por parámetro y ejecutar después con `apply()`. Un bloque accede al **contexto** donde se definió (si cambia una referencia externa, el bloque lo ve). Se pueden currificar como en Haskell. **Diferencia con Haskell:** las lambdas de Haskell **siempre devuelven un valor**; un bloque de Wollok puede devolver valor **o** producir efecto colateral.

**Colecciones.** Representan relaciones 1 a N. `List` (con orden, admite repetidos) vs `Set` (`#{}`, sin repetidos, sin orden: no entiende `last()`).

| Mensaje | Qué hace | Efecto sobre la colección original |
|---|---|---|
| `filter({ x => ... })` | Devuelve **otra** colección con los que cumplen | Ninguno |
| `map({ x => ... })` | **Transforma** cada elemento (puede cambiar el tipo) | Ninguno |
| `sum({ x => ... })` | Suma el número que da el bloque por elemento | Ninguno |
| `any`, `all`, `count`, `find`, `max`/`min`... | Preguntas sobre los elementos | Ninguno |
| `forEach({ x => ... })` | Ejecuta una acción por elemento | **El efecto lo producen las acciones** |
| `add`, `remove` | Modifican la colección | **Sí** |

*Por qué `filter`/`map` no tienen efecto colateral:* preguntar "¿cuáles clientes me deben plata?" **no puede hacerme perder** la referencia a los que sí pagaron. **Usar `map` para ejecutar efectos es un error conceptual** (para eso es `forEach`).

*Casos borde de colecciones:* `all` sobre una colección **vacía** da `true` (verdad vacía, igual que `forall` en Prolog); `max` sobre una vacía **falla** (hay `maxIfEmpty`); `map` sobre una vacía devuelve vacía (no hace falta un `if isEmpty`).

**Polimorfismo en las colecciones:** `misiones.filter({ m => m.esDificil() })` funciona porque **cada misión entiende `esDificil()`**; Shrek **delega** en cada una sin importarle cómo lo calcula.

### 4.5 Clases, instancias y wko

**Clase — qué es y por qué.** Un **molde** que define **comportamiento y estructura compartidos**. *Por qué existe:* tres libros como wko tienen **código duplicado** (mismo `esCaro()`, mismo `aumentar()`, solo cambia el valor del precio); la clase define eso **una sola vez**.
- **Instancia**: un objeto concreto creado con `new`, con **sus propios valores** (las referencias de la clase se llaman **variables de instancia**).
- **Method lookup con clases**: se busca el método **en la clase del receptor** y se ejecuta **con el estado del receptor**. *El método se busca en la clase; los atributos se resuelven en la instancia.*
- **Tipo** = conjunto de mensajes que entiende un objeto. Si se consideran todos, lo define la clase; pero **un objeto puede tener muchos tipos** (un libro es "libro", "algo que sabe decir si es caro" como un celular, y "objeto genérico que se muestra por consola").
- **`self`**: el **objeto receptor** del mensaje.

**¿Objeto anónimo, wko o clase?**

| Opción | Cuándo conviene | Ejemplo |
|---|---|---|
| **Objeto anónimo** | **Alcance acotado**: un test, un requerimiento puntual; no importa que tenga nombre | Pasajero de prueba en un test |
| **wko** | Concepto de negocio **único**, con comportamiento propio | `pepita`, `monedero` |
| **Clase** | **Múltiples objetos** con el mismo comportamiento que solo difieren en **valores** | Libros, viajes |

**Regla de oro:** **clases distintas solo si hay *comportamiento* distinto**. Si solo cambian los valores, **instancias distintas de la misma clase** (los tres descuentos del 5/10/20% son **una clase y tres instancias**, no tres subclases; las 32 piezas de ajedrez son 32 instancias de `Pieza` salvo que se muevan distinto).

**Un wko puede heredar de una clase** (`object pepita inherits Ave`): sirve cuando algo es **único y con nombre** pero comparte comportamiento con otros.

### 4.6 Inmutabilidad, identidad e igualdad

- **Inmutable**: una vez construido no cambia (un punto, un mail). **Value objects**: representan un **valor** del dominio (número, string, fecha, color, mail, punto). Las operaciones **construyen objetos nuevos** (`punto + punto` devuelve un punto nuevo).
- **Por qué querer inmutables:** **no tienen efecto colateral** → el **testing** se simplifica (menos contextos posibles) y es más fácil **compartirlos** (incluso concurrentemente). Ejemplo: si los strings fueran mutables y dos personas compartieran `"pedro"`, cambiar el nombre de una cambiaría el de la otra. *El paradigma permite el efecto; **elegimos** no usarlo cuando no hace falta.* Conecta con el **paradigma funcional** (sin efecto colateral).
- **Identidad (`===`)**: ¿es **el mismo** objeto? La resuelve la VM, **no se puede cambiar**.
- **Igualdad (`==`)**: ¿**representan lo mismo**? **Por defecto funciona igual que la identidad**; se **redefine** (`override method ==(otro)`) para decir cuándo dos objetos equivalen (dos mails con mismo asunto, emisor y receptor).
- **Recomendación:** preguntar **siempre por igualdad**; la identidad se reserva para optimización (si `==` es costoso y hay una sola instancia) o casos raros.

### 4.7 Herencia, `self` y `super`

**Qué es y por qué.** Cuando varias clases son polimórficas y se comportan de forma **muy parecida pero no idéntica**, hacen falta clases distintas, pero no querés **repetir el código común**: se arma una **superclase** (concepto más **general**, con el comportamiento por defecto) y **subclases** (**especializaciones**). Las subclases **heredan** atributos y comportamiento y **redefinen** (`override`) lo que cambia.

*Ejemplo explicado — las aves:* `Ave` (energía, `volar`, `comer`); el `Petrel` además cuenta los km volados; la `Torcaza` vuela 1 km antes de comer.

**Method lookup con herencia** (versión completa):
1. Se busca el método en la **clase del receptor** (o en el **propio wko** si es un wko).
2. Si no está, se sube a la **superclase**, y así sucesivamente.
3. Si no está en ninguna, se llega a **`Object`**; si tampoco, error: `MessageNotUnderstoodException`.

**`override` y `super`.**
- `override` marca que la subclase **redefine** un método de la superclase: la nueva definición **pisa** a la anterior para las instancias de la subclase.
- **`super`**: hace que el lookup **saltee la clase actual** y empiece en la **superclase de la clase donde está escrito** el `super`. Sirve para **reutilizar** el método de la superclase sin copiar su código.
```wollok
class Petrel inherits Ave {
  var kilometrosVolados = 0
  override method volar(kilometros) {
    super(kilometros)                                   // reutiliza el volar de Ave
    kilometrosVolados = kilometrosVolados + kilometros
  }
}
```
*Por qué `super` y no `self.volar(...)`:* si el método redefinido llamara a `self.volar(...)`, el lookup volvería a encontrar **el mismo método de `Petrel`** → **loop infinito**.

| Pseudo-variable | ¿Dónde empieza el lookup? | ¿Cuándo se usa? |
|---|---|---|
| **`self`** | En la **clase del objeto receptor** (el lookup no cambia) | Para enviarle mensajes **al propio objeto** (la torcaza hace `self.volar(1)` y reutiliza lo de `Ave`) |
| **`super`** | En la **superclase de la clase donde está escrito** | Para reutilizar la versión de la superclase |

En ambos casos **el objeto receptor es el mismo**; solo cambia **desde dónde se busca**. *Clave de Template Method:* aunque el código esté en la superclase, `self.algo()` **busca primero en la subclase** del objeto real.

**Clases abstractas y concretas.** **Abstracta**: agrupa comportamiento de sus subclases y **no se instancia** (`Ave`). **Concreta**: tiene sentido instanciarla. En Wollok **no hace falta declararlo**: si nunca se hace `new Ave()`, es abstracta "naturalmente". Un **método abstracto** no tiene cuerpo: obliga a las subclases a implementarlo. No todas las superclases son abstractas.

**Qué se reutiliza con herencia — dos formas:** (1) **agregar** comportamiento usando lo heredado (`Salon.cuantoCobra` usa `self.costoBase(...)` heredado de `Proveedor`); (2) **redefinir** lo heredado (`override` + `super`).

**Herencia de wko**: un wko puede heredar de una clase; el lookup arranca **en el propio wko**, luego su clase, luego las superclases.

**Qué NO hacer con herencia:**
- **Subclasificar por características *temporales*** (joven/adulto, feliz/aburrido, alumno/profesor): **una instancia no puede cambiar de clase** ni pertenecer a dos. *Buena práctica:* armar la jerarquía por algo **intrínseco** del objeto, que lo acompañe **toda su vida**.
- **Heredar solo para reutilizar código** sin relación "es un" (una `Pila` que hereda de `Lista` hereda una interfaz enorme cuando solo necesita `push`/`top`/`pop`).
- **Subclasificar cuando solo cambian valores** (usar instancias).
- **Combinatoria de subclases** (ver 4.8).

### 4.8 Herencia vs composición (la pregunta más tomada de Objetos)

| | Herencia | Composición |
|---|---|---|
| Relación | Entre **clases** (**estática**, se decide al escribir el código) | Entre **instancias** (**dinámica**): un objeto **conoce** a otro y le envía mensajes |
| Idea | "**es un**" | "**tiene un**" |
| Interfaz | La subclase hereda **toda** la interfaz de la superclase | Se expone **solo lo que se quiere** |
| ¿Puede cambiar en el tiempo? | ❌ No: la clase queda fija | ✅ Sí: con `var`, se **cambia la referencia** |
| Punto de vista | **Uno solo** (herencia simple: "un solo tiro") | Varias referencias a la vez |
| Costo | Pocos objetos | **Más objetos** (relación costo/beneficio) |

**El criterio de decisión (para justificar):**
- Si lo que distingue a los objetos **puede cambiar durante su vida** → **composición** (la pesista cambia de disciplina con `pesista.disciplina(otra)`; la tarea cambia su complejidad).
- Si es **intrínseco y no va a cambiar** → **herencia** es válida (una tarea simple **no se convierte** en compuesta).
- Si hay **dos criterios de clasificación independientes** (simple/compuesta **y** complejidad mínima/media/máxima): **la herencia permite un solo punto de vista** → uno va por herencia y el otro por **composición**. ¿Cuál? Se le **pregunta al usuario** qué cambia (respuesta del ejemplo: la complejidad cambia, simple↔compuesta no → herencia para simple/compuesta, composición para la complejidad).

**La señal clásica de herencia mal usada — explosión de subclases:** `PedidoExpressConEfectivo`, `PedidoExpressConTarjeta`, `PedidoNormalConEfectivo`, `PedidoNormalConTarjeta`… Hay **dos dimensiones que varían independientemente** (tipo de pedido × medio de pago) y se las mezcló en una sola jerarquía → **N × M clases**, duplicación, y **un pedido no puede cambiar de medio de pago** (la clase queda fija). Solución: **composición**: el pedido **tiene** un medio de pago (objeto polimórfico) y se lo puede cambiar. Agregar un medio nuevo = **una clase nueva**; agregar un tipo de pedido nuevo = **una clase nueva**, sin multiplicar.

### 4.9 Diseño: cohesión, acoplamiento, heurísticas

**Diseñar** es (1) encontrar los **componentes**, (2) definir **qué responsabilidades** tiene cada uno (su alcance: qué hace y qué **no** hace) y (3) sobre todo, definir las **relaciones** entre ellos. **No es "hacer cajitas" ni saber UML**: el diseño ocurre en la cabeza; el código o un diagrama son formas de **comunicarlo**. Componentes en tres niveles: **micro** (objeto/clase/función/predicado), **meso** (conjunto de objetos con un objetivo), **macro** (módulos). Un diseño es "bueno" según atributos de calidad: **simple, mantenible, flexible, robusto, coherente**.

**Cohesión.** Una clase es **cohesiva** si tiene un **objetivo claro y definido**; un método, si se concentra en **una sola cosa**. *Por qué importa:* un objeto/método que hace varias cosas cambia por varias razones y es difícil de entender y testear. Prácticas: **separar métodos con efecto de los que no** (calcular el total vs emitir la factura) y **extraer ideas repetidas** a un método con nombre.
- *Síntoma:* una clase `Alumno` con un `if` por "tipo de alumno" (estudioso/vago/hijo del rigor) **mezcla** responsabilidades → **reificar** el criterio en objetos.

**Acoplamiento.** El **grado de conocimiento** que un componente tiene de los demás. **Acoplamiento cero no tiene sentido** (hay que relacionarse); se busca **bajo acoplamiento**: que un cambio **interno** en un componente no obligue a cambiar a todos los que lo usan.
*Ejemplo:* `Vago.estudiaPara` usa `alumno.notas().last() < 6` → conoce que el alumno guarda las notas en una **colección ordenada**; si cambia a un `Set`, `last()` no existe y se rompe. Mejor: `alumno.notaUltimoExamen() < 6` o `!alumno.aproboUltimoExamen()` (**responsabilidad del alumno**). *Delegar* baja el acoplamiento.
*Ejemplo 2:* `parcial.cantidadPreguntas() > 5` → `parcial.esDificil()`: la regla queda en **un solo lugar** y el concepto "difícil" queda **reificado** con nombre.

**Heurísticas de buen diseño**

| Heurística | Idea (y por qué) |
|---|---|
| **Evitar ideas repetidas** | Extraer lo que varía a un método con nombre (cada método hace una cosa; no hay que corregir en N lugares) |
| **Interfaz > implementación** | Pensar **cómo se usa** el objeto (`factura.cancelar()`) y no cómo está hecho (`factura.montoPendiente(0)`) |
| **Objetos chicos > pocos objetos grandes** | Cada uno con una responsabilidad clara; cuidado con el **Middle Man** (objeto que solo delega sin aportar) |
| **Composición > herencia** | La herencia es rígida (estática, un solo tiro, una taxonomía); la composición permite **jerarquías polimórficas intercambiables** (con costo: más objetos) |
| **Reificar conceptos del negocio** | Todo concepto importante para el usuario es una **abstracción** (objeto, clase, método o constante) con el **mismo nombre** que en el negocio. *Smell:* necesitar un comentario para aclarar lo que el código podría decir (`casa.pisos() > 2` → `casa.esComplicada()`). Suele indicar **falta de delegación** |
| **Delegar** | Preguntarle a cada objeto lo que sabe en vez de meterse en su estructura interna |
| **Acotar el efecto** | Controlar mutaciones; separar **estado** de lo **calculable** y **acciones** de **preguntas**; preferir inmutables donde se pueda |
| **No todo tiene que ser flexible** | La flexibilidad agrega complejidad: usarla donde haga falta (no "pasarse de rosca") |

### 4.10 Patrones de diseño del curso

**Idea común:** son soluciones **catalogadas** (Gang of Four) a problemas de diseño frecuentes. En el examen no alcanza con nombrar el patrón: hay que decir **qué problema resuelve en este caso** y **qué beneficio trae**.

#### Strategy
**Qué es.** Un objeto **delega** una parte de su comportamiento en **otro objeto intercambiable** (la estrategia). Todas las estrategias son **polimórficas** entre sí. Se basa en **composición**.
**Por qué existe.** Evita `if` por tipo y subclasificar por algo que **cambia**: el comportamiento queda **encapsulado en un objeto**, y se **cambia en cualquier momento** reemplazando la referencia, **conservando la identidad** del objeto principal (con herencia habría que crear otro objeto).
```wollok
class Alumno {
  var property criterioParaEstudiar            // la estrategia (var → se puede cambiar)
  method estudiaPara(parcial) = criterioParaEstudiar.estudiaPara(parcial, self)
}
object estudioso { method estudiaPara(parcial, alumno) = true }
object vago      { method estudiaPara(parcial, alumno) = !alumno.aproboUltimoExamen() }
object hijoDelRigor { method estudiaPara(parcial, alumno) = parcial.esDificil() }
```
*Ejemplos de la cursada:* criterio de estudio del alumno, disciplina del pesista, **complejidad** de la tarea (reemplaza números mágicos y `if`s repetidos en dos lugares), criterio de derroche del cliente, criterio de colapso de la caja, cargo del funcionario.
*Beneficios:* sin `if`/números mágicos; responsabilidades separadas (**testeables por separado**); cambio **dinámico**; aparece una **abstracción nueva** que estaba escondida. *Costos:* **más objetos**; construir es más complejo; el comportamiento queda **distribuido** en otro objeto.
*Si las estrategias necesitan datos distintos:* la firma debe incluir **todo lo que cualquiera necesite** (`validarCausa(causa, funcionario)`) para **seguir siendo polimórficas**.
*Discusión de diseño (pasar `self` o solo el dato):* `complejidad.costo(tarea)` (menos cambios de interfaz si hace falta otro dato, pero más acoplamiento posible) vs `complejidad.costo(tiempo)` (menos acoplamiento, pero hay que cambiar la firma si cambia lo que se necesita). **Es un trade-off.**

#### Template Method
**Qué es.** La **superclase define el esqueleto de un algoritmo** y deja uno o más **huecos** (métodos **abstractos**, llamados **primitivas** o *hooks*) que cada **subclase** completa.
```wollok
class Contenido {
  const presupuesto
  method esInteresante() = presupuesto > 5000000 && self.cumpleCriterioInteresante()   // template method
  method cumpleCriterioInteresante()                                                    // primitiva abstracta
}
class Serie inherits Contenido {
  const temporadas
  override method cumpleCriterioInteresante() = temporadas < 5
}
class Pelicula inherits Contenido {
  const anioEstreno
  override method cumpleCriterioInteresante() = anioEstreno == new Date().year()
}
```
*Por qué es mejor que usar `super` en cada subclase:* con `super` cada subclase **puede olvidarse de llamarlo** y saltear la validación común; con el template method **el esqueleto no se toca** y si una subclase no implementa la primitiva, **falla**.
*Cuántos objetos hay:* **uno** (una serie o película), pero necesita **al menos dos clases** para tener el comportamiento completo. El lookup: `serie.esInteresante()` → se encuentra en `Contenido` → dentro, `self.cumpleCriterioInteresante()` → `self` es la serie → el lookup **vuelve a empezar en `Serie`**.
*Uso:* el **orden/estructura** del algoritmo es fijo y varían ciertos pasos; se basa en **herencia**.

#### Strategy vs Template Method
| | Strategy | Template Method |
|---|---|---|
| Mecanismo | **Composición** (delegar en otro objeto) | **Herencia** (subclases completan un hueco) |
| Objetos | **Dos**: el que delega y la estrategia | **Uno**: la instancia de la subclase |
| ¿Cambia en runtime? | ✅ Sí (se cambia la referencia) | ❌ No (la clase es fija) |

Se **combinan**: `Pesista` usa Strategy con su `disciplina`, y `Disciplina` usa Template Method; `Tarea` usa Strategy con `Complejidad`, y `Complejidad.costo()` es un Template Method con `costoExtra` como hook.

#### Composite
**Qué es.** Una **estructura jerárquica** donde **ramas y hojas son polimórficas** (misma interfaz): quien las usa **no distingue** si es simple o compuesta; la **rama contiene componentes del mismo tipo**, así que se **anidan n niveles**.
```wollok
class TareaSimple    { const tiempo  method costoTotal() = tiempo * 25 }
class TareaCompuesta { const subtareas = []  method costoTotal() = subtareas.sum({ t => t.costoTotal() }) }
```
*Ejemplo:* archivos y directorios (se puede abrir/copiar/eliminar a ambos; un archivo nunca se convierte en directorio). *Cuándo:* "algo contiene cosas **de su mismo tipo**" ("sub-causas de cualquier tipo, incluso complejas").
> ⚠️ **Composite ≠ composición.** *Composición:* un objeto **conoce a otro** (un cliente tiene proyectos, una tarea tiene su complejidad). *Composite:* una **jerarquía de ramas y hojas polimórficas** donde las ramas contienen otros componentes del mismo tipo.

**Cómo elegir el patrón**
| Situación | Patrón |
|---|---|
| Varias formas intercambiables de hacer algo, o que **cambian en el tiempo** | Strategy |
| Algoritmo con **pasos fijos** donde varían algunos pasos según la subclase | Template Method |
| **Parte-todo recursivo**, tratar igual simple y compuesto | Composite |

### 4.11 Manejo de errores

**Qué es una excepción.** Un evento que **altera el flujo normal** de mensajes entre objetos (de un error de hardware a dividir por cero o enviar un mensaje a una referencia nula). Cuando un objeto envía un mensaje **espera** que el receptor pueda hacerlo.

**Alternativas para modelar el error (y por qué la excepción gana):**
| Alternativa | Qué pasa | Por qué es mala |
|---|---|---|
| **Mirar a un costado** (`if (cantidad > 0) {...}` y no hacer nada si no) | No da error pero **tampoco cambia nada** | **Desconcertante**: quien envía el mensaje no puede saber que algo salió mal. **La peor opción** |
| **Códigos de error** (`return -1`) | El llamador **debe chequear** el valor | Números mágicos no autoexplicativos; con varios errores se encadenan `if`; al **propagar** entre métodos hay variables intermedias y `if` anidados solo para transportar el código |
| **Excepciones** | Se **lanza** una por cada condición fuera del flujo normal | ✅ **Elegida**: se separa el flujo normal del error y se propaga sola |

**Cómo se lanza:** `self.error("mensaje")` o `throw new UserException(message = "...")` (con `class UserException inherits Exception {}`).

**¿Dónde se atrapa?** Los **objetos de dominio generalmente no atrapan**: rara vez hay algo sensato que hacer. Dejar que la excepción **siga su curso**. Quienes sí atrapan: un **test unitario** (`assert.throwsException`) y la **interfaz de usuario** (para mostrar un mensaje entendible). **Nunca atrapar y no hacer nada** (ni siquiera loguear y seguir): oculta el problema.

**Excepciones de usuario/dominio** ("no hay saldo": las entiende el usuario y las corrige él) vs **de programa** ("división por cero", "no entiende el mensaje": las corrige un desarrollador).

**Buenas prácticas:**
- **To throw or not to throw:** una validación de negocio real (presupuesto insuficiente) **sí**; un estado **normal** (lista vacía de servicios) **no** es una excepción (y `map` sobre vacía ya anda).
- **Validar primero, modificar después:** si una acción puede fallar, **que la validación ocurra antes** de cambiar el estado; así **no queda el sistema inconsistente** (por ejemplo: si `transferir(origen, destino, monto)` primero **descuenta** a `origen` y recién después valida el límite de `destino` y lanza la excepción, el dinero ya salió y no llegó: estado a medias).
- **Consistencia en el retorno:** una **pregunta** devuelve **siempre el mismo tipo** (no `true` en un caso y excepción en otro: `method puedeTomar(viaje) = viaje.destino() == "Korn"`); una **acción** o no hace nada visible (éxito) o lanza excepción.
- **Separar pregunta (`puedeX`, sin efecto, booleano) de acción (`hacerX`, con efecto o excepción)** y dar **mensajes de error específicos** por condición.
- **No usar `try/catch` solo para simular un valor de retorno** (devolver 0 / -1).

### 4.12 Testing en Wollok

**Qué es un test unitario automatizado.** Código que describe una **situación** (enviando mensajes) y especifica el **resultado esperado**.
- **Unitario**: prueba **una sola cosa** (si falla, sabés qué fue).
- **Automático**: valida la máquina, no una persona; se pueden **re-correr todos** al refactorizar (**test de regresión**).
- **Independiente**: cada test arranca del **estado inicial** (el ambiente se reinicia).
- **Información sintética y precisa**: cuando falla informa qué se esperaba y qué se obtuvo.

**Resultados:** ✓ **Ok**; ✗ **Falla** (`AssertionException`: corrió pero el resultado no es el esperado); ✗ **Error** (`EvaluationError`: algo impidió terminar, p. ej. división por cero). Al fallar **se corrige la solución, no el test**.

**`describe`, fixtures y orden de ejecución:** el `describe` agrupa tests y define **variables compartidas**, un `initialize()` y **métodos auxiliares**. Orden por cada test: (1) reseteo del ambiente → (2) inicialización de variables del `describe` → (3) `initialize` → (4) el test. Las referencias **se reinician antes de cada test** (siguen siendo independientes).

**`assert`:** `that`, `notThat`, `equals(esperado, actual)`, `notEquals`, `throwsException(bloque)` (algún error; **mínima** restricción), `throwsExceptionWithMessage(mensaje, bloque)` (media), `throwsExceptionLike(excepcion, bloque)` (tipo **y** mensaje; máxima). El código que debe fallar va **dentro de un bloque**; si **no** lanza, el test **falla**.

**¿Qué probar? ¿Cuánto?**
- **Clases de equivalencia**: grupos de entradas que se comportan igual → **un test representativo por clase** (volar 5 km y volar 10 km son lo mismo mientras quede energía positiva; volar 91 km la deja en −1, otra clase). Los **valores límite** ayudan a encontrarlas (`energia > 50`: clase "50 o menos" y "51 o más"). **Los casos de error también son una clase.**
- **Code coverage**: % de código cubierto; **no se busca 100%** (los tests pierden valor al testear getters y lógica trivial); es una **medida, no un fin**.
- **Tests sociales vs solitarios (Fowler)**: *sociales* prueban la unidad **con sus dependencias reales**; *solitarios* la prueban **sola con objetos de resguardo** → siguen siendo unitarios.
- **Objetos de resguardo (stubs / mocks / impostores)**: **polimórficos** con los reales pero **simples, rápidos, determinísticos y fáciles de configurar**. Se usan cuando hay **dependencias**, **efecto colateral** (BD, mails), procesos **no determinísticos** (hora actual, red) o **juegos de datos complejos**. Pueden ser una clase de prueba o un **objeto anónimo** (`const facturaPrueba = object { method saldo() = 150 }`). *Ejemplo del parcial:* si algo depende de la **fecha de hoy**, que la pida a otro objeto (`calendario`) para reemplazarlo por un stub.
- **Objetos anónimos**: ideales para armar dobles de prueba sin modelar de más; son **polimórficos** con los wko reales.

### 4.13 Diagrama de clases (UML): receta
1. **Una caja por clase** con tres partes: **nombre**, **atributos** (referencias), **métodos**. Los **wko** se dibujan como objetos y las **instancias** puntuales no van (son objetos, no clases).
2. **Herencia ("es un")**: flecha con **triángulo (vacío/cerrado)** que va de la **subclase** a la **superclase**. Es entre **clases**.
3. **Asociación ("tiene")**: flecha **abierta** con el **nombre del atributo** y la **cantidad** (`1` o `*`). Es entre **objetos**. Dice **a quién le pregunta**, no le da métodos.
4. **"Usa"**: línea **punteada** para lo que se **pide pero no se guarda** (parámetros, valores calculados).
5. **Métodos/clases abstractas** en **cursiva**.
6. **Una nota por patrón** (Template Method, Strategy, Composite) indicando el rol de cada clase. *Dónde se ve cada uno:* **Template Method** = superclase con el método concreto y el abstracto; **Strategy** = asociación hacia la interfaz/superclase de las estrategias; **Composite** = la flecha de la **rama** que **vuelve a la superclase** (`TareaCompuesta → Tarea`, atributo `subtareas`, `*`).
7. **Coherencia con el código**: cada `inherits` = herencia; cada atributo que referencia a otra clase = asociación (`const x = []` → `*`); la **multiplicidad** debe coincidir.

### 4.14 Cómo aparece todo esto en el final (los 6 enunciados de 2026) y cómo responder

**Receta para "solución superadora (con diagrama)":**
1. **Listar los problemas** (cada uno con su concepto: `if` por tipo, herencia por criterio que cambia, lógica repetida, responsabilidad mal ubicada, efecto antes de validar…).
2. **Para cada problema**, la solución **y el concepto que la justifica** (polimorfismo, composición, delegación, Strategy, Template, Composite, encapsulamiento).
3. **Código de todas las clases que cambian**, incluyendo los objetos polimórficos concretos.
4. **Diagrama estático** (4.13) coherente con el código.
5. **Mostrar que el caso nuevo** (anuncios, motos, nuevo miembro, nueva familia) **se agrega creando una clase/objeto, sin tocar el resto**.
6. Cerrar con **qué conceptos del paradigma se aplicaron y qué beneficio aportan**.

**Cómo se responde cada afirmación típica de V/F** (siempre **hablando de ambas soluciones** si hay dos):
- **"Hay buen uso de polimorfismo"** → ¿objetos distintos entienden el mismo mensaje y el que lo envía no los distingue? Un `if` por tipo/string **no** es polimorfismo.
- **"Hay problemas de delegación / responsabilidades"** → ¿quién tiene los datos? ¿quién calcula? Si un objeto le pide datos a otro para decidir él (un `Biblioteca` que hace `socio.categoria() == "oro"` para decidir él), la responsabilidad está mal ubicada.
- **"Se pueden agregar nuevos tipos/reglas sin modificar código existente"** (abierto/cerrado) → si agregar un caso implica **editar un `if`**, no; si implica **crear una clase que implemente la misma interfaz**, sí.
- **"Se puede cambiar el tipo/medio/rol de un objeto existente"** → con herencia **no** (la clase queda fija); con composición **sí**.
- **"Los objetos son polimórficos con X"** → ¿hay un **contexto** donde **el mismo emisor** les envía **el mismo mensaje**?
- **"No hay lógica repetida"** → ¿dos clases hermanas repiten el mismo cálculo? → subir a superclase o delegar a un objeto común.
- **"Es incorrecto usar `map` para ..."** → `map` **transforma**, no ejecuta efectos; para efectos, `forEach`.
- **"Si falla a mitad, el sistema queda inconsistente"** → ¿se modifica estado **antes** de la operación que puede fallar?
- **"Alcanza con que X sea una lista de ..."** → ¿tiene responsabilidades propias (quién decide, qué pregunta)? Si sí, es un **objeto**, no una lista.
- **"La solución podría ser más declarativa"** → ¿hay variables locales, `forEach` acumulando, `if` en cadena? Usar `all`/`any`/`sum`/`filter`/`map`.
- **"Faltan buenas abstracciones del dominio"** → ¿hay conceptos del enunciado **sin objeto** (`criterio`, `miembro`, `medio de pago`)?

**Detección de errores conceptuales** (consigna "detectar errores y corregir"): strings/booleanos como "tipo" (`tipo == "metodo"`); **valores o nombres hardcodeados**; variables locales como acumuladores con `forEach` (usar `sum`/`all`/`count`); **`||` vs `&&`** mal puestos respecto del enunciado (leer los "y"/"o" con lupa); **efectos colaterales** donde el enunciado dice que no debe haberlos (si la validación falla, no debe haber cambios); **retorno inconsistente** (devolver un string de error en vez de lanzar excepción); **estado modificado desde afuera** (rompe encapsulamiento); **`var` donde alcanza `const`**.

*Para un método con efecto condicionado (estilo "si no se puede, no debe haber efectos"):* **primero la pregunta** (`puedeHacerlo(...)`, sin efectos), **después la acción**; un "doble costo" o un "mínimo cero" se **delega al objeto que sabe** (polimorfismo) y el piso va **en un solo lugar**.

### 4.15 Trampas V/F en Objetos (con el razonamiento de cada una)
- **"El polimorfismo requiere herencia."** Falso: alcanza con entender el mensaje (wko, clases distintas, anónimos). (4.3)
- **"Para ser polimórficos deben entender *todos* los mismos mensajes."** Falso: **al menos uno**, y en un **contexto**. (4.3)
- **"`const` hace inmutable al objeto."** Falso: no se reasigna la **referencia**; el objeto puede mutar. (4.2)
- **"`==` y `===` son lo mismo."** Falso: `===` es identidad (VM, no cambia); `==` es igualdad (por defecto igual a identidad, **redefinible**). (4.6)
- **"Un wko se instancia con `new`."** Falso: es único; las clases se instancian. (4.5)
- **"Strategy se implementa con herencia."** Falso: es **composición** + polimorfismo (la herencia está en Template Method). (4.10)
- **"Composición y Composite son lo mismo."** Falso. (4.10)
- **"Una clase abstracta se instancia."** Falso. (4.7)
- **"Atrapar una excepción y no hacer nada es válido."** Falso: oculta el error ("mirar al costado" disfrazado). (4.11)
- **"Los códigos de error son más seguros que las excepciones."** Falso: el llamador puede olvidar chequearlos. (4.11)
- **"`filter` modifica la colección original."** Falso: devuelve otra. (4.4)
- **"Con herencia se puede cambiar el tipo de un objeto en runtime."** Falso: la clase es fija; para cambiar en el tiempo, **composición**. (4.8)
- **"Más herencia = más reutilización."** Falso: herencia para reutilizar sin "es un" es una mala señal; reutilizar con **composición y delegación**. (4.7)
- **"Los métodos con `=` no pueden tener efecto."** En la práctica `=` es para **expresiones**; con efecto usá llaves. (sintaxis)
- **"Siempre conviene que todo sea flexible."** Falso: la flexibilidad agrega complejidad; usarla donde hace falta. (4.9)

---

## 5. Lectura de código en Smalltalk (fuera de tus apuntes)

Los modelos de examen traen código **en Smalltalk y Wollok**. Esto no está en tus clases; es lo mínimo para leerlo:

| Smalltalk | Wollok equivalente |
|---|---|
| `^ x` | `return x` |
| `x := 5` | `x = 5` |
| `cliente pagar: 100` | `cliente.pagar(100)` |
| `empresa vender: producto a: cliente` | `empresa.vender(producto, cliente)` |
| `cond ifTrue: [ ... ]` | `if (cond) { ... }` |
| `cond ifTrue: [ ... ] ifFalse: [ ... ]` | `if (cond) { ... } else { ... }` |
| `#Clase>>metodo` | método `metodo` de la clase `Clase` |
| `lista do: [ :e | ... ]` | `lista.forEach({ e => ... })` |
| `lista select: [ :e | ... ]` | `lista.filter({ e => ... })` |
| `lista collect: [ :e | ... ]` | `lista.map({ e => ... })` |
| `lista detect: [ ... ]` | `lista.find({ ... })` |
| `lista inject: 0 into: [ :a :e | ... ]` | `lista.fold(0, { a, e => ... })` |
| `self` / `super` | `self` / `super` |

Los mensajes **de palabra clave** (`a: b c: d`) llevan los argumentos intercalados con el nombre. Todo método devuelve `self` si no tiene `^`.

---

## 6. Checklist para repasar (autoevaluación)

**Funcional**
- [ ] Explico transparencia referencial con un ejemplo y un contraejemplo.
- [ ] Sé aplicar eta reduction y decir cuándo **no** se puede.
- [ ] Sé qué termina y qué no con listas infinitas (`foldr` vs `foldl`, `any`, `all`, `sum`).
- [ ] Distingo polimorfismo paramétrico y ad-hoc y sé inferir el tipo de una expresión.
- [ ] Sé cuándo usar lambda y cuándo nombrar la función.
- [ ] Sé escribir una función de orden superior que abstraiga un patrón repetido.

**Lógico**
- [ ] Explico unificación, `is` y `=`, y por qué hace falta generador.
- [ ] Escribo `forall`, `not`, `findall` correctamente y detecto la variable libre.
- [ ] Identifico la verdad vacía en un `forall`.
- [ ] Sé qué es inversibilidad y cómo se arregla un predicado no inversible.
- [ ] Reconozco los code smells y sé reescribirlos.
- [ ] Escribo tests PlUnit (`fail`, `nondet`, `set`).

**Objetos**
- [ ] Defino polimorfismo con los 3 participantes y un ejemplo.
- [ ] Hago el method lookup con `self` y `super` sin dudar.
- [ ] Decido herencia vs composición según "cambia en el tiempo".
- [ ] Reconozco Strategy / Template Method / Composite y justifico.
- [ ] Dibujo un diagrama de clases con las convenciones correctas.
- [ ] Manejo errores con excepciones (dónde se lanzan y dónde se atrapan).
- [ ] Escribo tests con `assert`, stubs y clases de equivalencia.

**Transversal**
- [ ] Puedo comparar declaratividad, polimorfismo, estado/efecto y testing entre los tres paradigmas con ejemplos cortos.

---

## 7. Qué NO está cubierto en tus apuntes (completar si podés)

- **Funcional**: `clase02.md` y `clase07.md` están vacías en tu repo. Si hubo clases ahí (por la numeración, probablemente sobre pattern matching/tipos o recursividad), revisá los apuntes en papel.
- **Lógico**: `clase13.md` está vacía.
- **Objetos**: no hay `clase25` (salto de 24 a 26) ni nada posterior a `clase27`. Si hubo una clase sobre otro tema (ej. polimorfismo avanzado o testing), faltaría ese contenido.
- Smalltalk: la sección 5 sale de conocimiento general, no de tus clases.
- Los ejemplos de código de esta guía **no fueron ejecutados** (no hay GHC ni SWI-Prolog en el entorno donde trabajé): son los de tus apuntes o variantes mínimas; si alguno te hace ruido, probalo antes de memorizarlo.

---

## 8. Qué toman los finales reales (patrones de 6 enunciados de 2026 + 2 modelos)

> Esta sección sale de analizar los finales de 13/02, 21/02, 19/05, 18/07, 01/08 y 30/09 de 2026, más los dos modelos anteriores. **No hay resoluciones acá**: solo qué se repite y cómo responderlo. Los ejemplos que uso son inventados, distintos de los del examen.

### 8.1 Estructura fija
- Siempre hay **3 partes, una por paradigma** (el orden cambia: a veces Lógico → Funcional → Objetos, a veces Funcional → Lógico → Objetos). Como tenés que sacar 50% en cada una, **ninguna parte se puede regalar**.
- Las consignas casi nunca dicen "implementá X" a secas: piden **implementar + explicar qué concepto se usa y para qué**. Si escribís el código y no nombrás el concepto, perdés puntos.

### 8.2 Lógico: lo que se repite (aparece en los 6)
| Tipo de consigna | Qué evalúan | Cómo encararla |
|---|---|---|
| "¿Qué pasa con la consulta X?" / completar cuadro (ideal vs código vs justificar) | `forall` + **verdad vacía** + individuo que no existe + variable sin ligar | Para cada consulta, tres respuestas: (1) qué *debería* dar según el enunciado, (2) qué da el código, (3) por qué, nombrando el concepto (verdad vacía, falta de generador, universo cerrado) |
| "Analizar la **inversibilidad**" y corregir | Falta de **generador** | Decir: *"no es inversible respecto de X porque X no está ligada al llegar a forall/not/is"*, agregar el generador **antes**, y mostrar una consulta existencial de ejemplo con el resultado esperado |
| "¿Qué describe / para qué sirve el predicado? Dale un nombre expresivo" | **Expresividad**: nombres | Describir en lenguaje del dominio (no "recorre la lista…") y el nombre en forma de relación: `esCompatibleCon/2`, `cumpleTodosLosRequisitos/1`. Variables con nombres del dominio, no `X`, `Y`, `Algo`, `Otro` |
| "¿Se puede resolver sin `forall`?" | Equivalencia `forall` ≡ `not((C, not(A)))` | Reescribir con `not` y **ligar antes** con un generador. Aclarar que es lo mismo lógicamente |
| "Verificar que alguien **nunca** hizo algo" (alguien que quizá no figura en la base) | Universo cerrado + `not` + generador | Pensar: ¿existe una forma de saber que esa persona existe? Si la base no la lista como individuo, **no se puede** distinguir "no existe" de "existe y no hizo nada". Justificar con universo cerrado |
| "Detectar errores y corregir" código findall/forall | Variable libre en `findall`, variable anónima `_` donde hace falta ligar, `\=` mal puesto, falta de generador, resultados repetidos, diversidad "distintos" | Revisá línea por línea y listá: ¿qué variables están ligadas en cada punto? ¿hay duplicados? ¿cuenta lo que dice contar? |
| "Comparar dos soluciones en **expresividad y declaratividad**" | Dos versiones (una con `findall`+auxiliares, otra con `forall`+`member`) | Declaratividad = cuánto describe *qué* y no el *cómo* (menos pasos intermedios, sin armar listas innecesarias). Expresividad = cuánto se entiende por nombres y estructura. Pueden diferir: una solución puede ser muy declarativa y poco expresiva |
| "Qué cambia si el requerimiento pasa de *todos* a *al menos uno de cada uno*" | Cuantificación | *Todos los X cumplen P* → `forall(X, P)`. *Para cada X existe un Y* → `forall(X, (Y, ...))` (la acción tiene el generador de Y y el `member`) |
| "¿Es polimorfismo?" (V/F) | Functores + pattern matching | Sí si distintos functores se tratan con la misma consulta (`bebida(cerveza(..))`, `bebida(vino(..))`) pero cada uno con su cláusula; no cuenta si siempre se trata uno solo |

Conceptos nuevos que conviene tener presentes (no estaban tan marcados antes):
- **Relación simétrica**: si `a R b` implica `b R a` pero la base solo guarda un orden, se define un predicado nuevo con **dos cláusulas** (una por orden). Asegurá que sea **inversible**: las dos variables ligadas por los hechos de la base, no por una comparación. *(Ejemplo propio: `hermano/2` guardado un solo sentido; `sonHermanos/2` sirve para ambos.)*
- **"Al menos N distintos"**: `findall` + `length`, pero cuidando de que *sean distintos* (usar `distinct/2` o juntar valores que ya vienen sin repetir) y que la variable que identifica "a quién" esté ligada.
- **Diferencia `\=` vs `=`** y `\==`: `\=` es "no unifica"; con variables sin ligar se comporta raro. Siempre ligar antes.
- **Variable anónima `_`**: cada `_` es independiente; no sirve para exigir que dos posiciones coincidan.

### 8.3 Funcional: lo que se repite (aparece en los 6)
| Tipo de consigna | Qué evalúan | Cómo encararla |
|---|---|---|
| "Inferir/explicar el **tipo** de la función X" | Tipos, composición, aplicación parcial, polimorfismo | Paso a paso: tipo de cada función de la composición, qué argumento se aplica parcialmente, unificar variables de tipo. **Escribí el tipo final** y, si hay `Num a`, `Eq a`, anotá la restricción |
| "Definir el tipo `X` en base al modelo dado" | **Type synonyms**: `type Nombre = ...` | Mirar *cómo se usa* el tipo: si se aplica a una lista de síntomas y devuelve otra lista, es una función `[String] -> [String]`. Un `type` es solo un **alias**: no crea tipo nuevo ni agrega seguridad |
| "Funciones que son **transformaciones**" (un tipo que entra y sale igual, por ejemplo `Persona -> Persona`) | Funciones que reciben y devuelven datos del mismo tipo; **composición** para encadenar | Ver cada efecto/mejora como **función** `T -> T`; combinarlas con `.` o con `foldl`/`foldr` sobre una lista. Evitar repetir lógica: sacar a una función auxiliar la parte común y pasar lo que varía como parámetro |
| "¿Qué conceptos se aplican? ¿Dónde y para qué?" (te piden 3+) | Composición, aplicación parcial, orden superior, pattern matching, guardas, lambdas, listas por comprensión, **división en subtareas** (descomposición) | Formato obligatorio por concepto: **nombre + dónde aparece (la línea) + para qué se usa**. Ejemplo propio: *"aplicación parcial en `filter (> 18)`: fija un argumento para obtener un predicado reutilizable sin escribir lambda"* |
| "Reescribí para que aparezcan los conceptos que faltan" | Poder **agregarlos** de forma natural | No forzar: un `filter` con lambda grande → extraer predicado con nombre (**división en subtareas**) y usar composición/aplicación parcial para combinar |
| "Lista infinita: ¿se puede evaluar X?" | **Lazy evaluation** | Responder siempre con: (1) ¿qué parte de la lista necesita mirar la función? (2) ¿se puede cortar antes? Casos: `head`, `take n`, `any`, `takeWhile`, `&&`/`||` cortocircuitan → **sí**; `length`, `sum`, `all`/`foldl`, ordenar, `reverse` → **no**. Para `head . filter p` sobre infinita: termina **si existe** un elemento que cumple (si no existe, no termina) |
| "¿Se puede conocer el resultado luego de aplicar *todas* las de una lista infinita? ¿y de a una?" | Distinguir **aplicar una a una** (sí, cada resultado intermedio es una función) vs **acumular el resultado final** (no, requiere recorrer toda la lista) | Justificar con evaluación diferida: el valor intermedio se obtiene con `take n`; el final necesita el fin, que no existe |
| "V/F + justificar": ¿orden superior? ¿aplicación parcial? ¿termina con listas infinitas? ¿más expresiva? ¿más declarativa? | Todos los conceptos a la vez | Para cada inciso: *afirmo + concepto + línea del código*. En "más declarativa/expresiva" comparar **dos implementaciones equivalentes**: la recursiva con acumulador (cómo) vs la composición de `filter`/`map`/`sum` (qué) |
| "Evaluá estas consultas y justificá. Indicá errores o comportamientos inesperados" | Combinar lazy + tipos | Reducir **paso a paso**, y marcar cuál es el paso que diverge o falla de tipo (por ejemplo: aplicar una función que espera una lista a una lista infinita que nunca se recorre) |

Sintaxis que aparece en los modelos y conviene dominar:
- **Record update**: `planta { hidratacion = h }` crea una copia con ese campo cambiado (no modifica la original). Con record también: `planta { hidratacion = f (hidratacion planta) }`.
- **Secciones**: `(/ 2)`, `(+ 20)`, `(> 15)`, `(/= x)` = aplicación parcial de operadores. **Ojo**: `(- 1)` es el número −1, no una sección; usar `subtract 1`.
- **Tipos numéricos**: `Number` en estos enunciados es genérico; en Haskell real, `Num a => a`.
- **`type`** (alias) vs **`data`** (tipo nuevo con constructores).
- Funciones útiles de listas: `head`, `tail`, `elem`, `snd`, `fst`, `repeat`, `iterate`, `zip`, `takeWhile`, `any`, `all`, `foldr`, `foldl`, `concatMap`.

### 8.4 Objetos: lo que se repite (aparece en los 6)
Siempre hay una **solución dada con problemas** y se pide una de estas cosas (a menudo varias en el mismo examen):

1. **V/F justificando "siempre hablando de ambas soluciones"** (cuando hay dos soluciones). Típicas afirmaciones:
   - "Hay buen uso de polimorfismo" → ¿hay objetos distintos respondiendo el mismo mensaje y quien lo envía no los distingue? Un `if` por tipo/string **no** es polimorfismo (es lo contrario).
   - "Hay problemas de delegación / de responsabilidades" → ¿quién tiene los datos? ¿Quién hace el cálculo? Si un objeto le pide datos a otro para decidir él, la responsabilidad está mal puesta.
   - "Se pueden agregar nuevos tipos/miembros/reglas **sin modificar código existente**" → **abierto/cerrado**: si agregar un caso implica editar un `if`, **no**. Si implica crear una clase nueva que implemente la misma interfaz, **sí**.
   - "Se puede **cambiar el tipo/rol/medio de un objeto existente**" → herencia **no** (se decide al crear). **Composición** sí.
   - "Los héroes son polimórficos con las habilidades" (dos clases que entienden el mismo mensaje pero **no se usan en el mismo contexto**) → polimorfismo exige **un contexto en común** donde el que envía los usa indistintamente.
   - "Hay lógica repetida" → ¿se repite el mismo cálculo/estructura entre clases hermanas? Sí → subir a superclase o delegar a un objeto común.
   - "El método con `map` es incorrecto" → `map` se usa para **transformar**, no para **ejecutar efecto**; para efecto va `forEach`.
   - "Si falla a mitad, el sistema queda inconsistente" → ¿se modifica estado **antes** de validar o antes de una operación que puede fallar? Sí → inconsistencia; hay que **validar primero** y modificar después.
2. **"Detectar errores conceptuales y corregir"**. Revisá:
   - **Strings/booleanos como "tipo"** (`tipo == "metodo"`) → polimorfismo con objetos.
   - **Nombres/valores hardcodeados** (`miembro.nombre() == "alejandro"`) → el criterio debe ser un objeto/método, no un `if` por nombre.
   - **Variables locales como acumuladores con `forEach`** → usar `sum`, `all`, `any`, `count`.
   - **`||` vs `&&` mal usados** respecto del enunciado (leer *"y"* y *"o"* del enunciado con lupa).
   - **Efectos colaterales** donde el enunciado dice que no deben hacerse (por ej. cuando una validación falla).
   - **Retornos inconsistentes**: un método que devuelve un string de error en vez de lanzar excepción.
   - **Estado que se modifica desde afuera** (rompe encapsulamiento).
3. **"Realizar una solución superadora (con diagrama estático)"**. Receta:
   1. Listar los problemas encontrados (cada uno con su concepto).
   2. Para cada problema, la solución **y el concepto que la justifica** (polimorfismo, composición, delegación, encapsulamiento, Strategy, Template, Composite).
   3. Código de **todas** las clases que cambian (incluí los objetos polimórficos concretos).
   4. **Diagrama estático** (ver 4.13) con herencia/asociaciones/multiplicidades coherentes con el código.
   5. Si piden un caso nuevo (anuncios, motos, nuevo miembro): mostrar que se agrega **creando una clase**, sin tocar las existentes.
4. **Evaluadores / criterios / "consejo"**: un conjunto de objetos que **todos** deben aprobar → cada criterio es un objeto que entiende el mismo mensaje (`aprueba(candidato)`); el consejo los recorre con `all`. Para criterios con varias condiciones (compuestos) → un objeto que contiene otros criterios y responde el mismo mensaje (**Composite**). Evitar repetir lógica entre familias → una clase abstracta o un criterio parametrizable.
5. **Combinatoria de subclases** (`AutoConPass`, `AutoConSube`, `CamionConEfectivo`…): señal clásica de que se está usando **herencia para algo que varía de forma independiente** (tipo de vehículo × medio de pago). Se resuelve con **composición**: el vehículo *tiene* un medio de pago (objeto polimórfico) → el medio de pago puede cambiarse en tiempo de ejecución.
6. **"Qué cambios habría que hacer si se agrega X"** (motos, nuevo tipo de miembro). Se contesta mirando el diseño: ¿cuántas clases hay que tocar? ¿Hay que crear una sola? Nombrar conceptos que ayudan: **polimorfismo, delegación, composición, abierto/cerrado**.
7. **Implementar un método con reglas de negocio y efectos** (el `estrenar` de una compañía, etc.): *primero preguntar (validar) sin efectos, después actuar*. Si la validación falla, no debe haber ningún cambio. Para "doble/mínimo cero": delegar en el objeto que sabe cómo sufre el desgaste (polimorfismo), y que el piso en cero esté en un solo lugar.
8. **"Explicar qué conceptos del paradigma se aplicaron y qué beneficios aportan"**: lista de conceptos con **beneficio concreto** (no solo el nombre). Beneficio = "se puede agregar X sin tocar Y", "cada objeto tiene una responsabilidad", "se puede cambiar Z en tiempo de ejecución", "se evita repetir lógica".

### 8.5 Frecuencia de temas (para priorizar el tiempo de estudio)
| Tema | Aparece en | Prioridad |
|---|---|---|
| Polimorfismo (en los 3 paradigmas) | Casi todos los exámenes | ★★★ |
| Declaratividad / expresividad | Todos los paradigmas, en V/F y en comparaciones | ★★★ |
| Inversibilidad + generador (`forall`, `not`) | Lógico en todos | ★★★ |
| Tipos en Haskell (inferir, definir `type`) | Funcional en todos | ★★★ |
| Lazy evaluation / listas infinitas | Funcional en 4 de 6 | ★★★ |
| Composición (como herencia vs composición) + abierto/cerrado | Objetos en todos | ★★★ |
| Orden superior / aplicación parcial / composición (funcional) | Funcional en todos | ★★★ |
| Diagrama estático | Objetos en ~la mitad | ★★ |
| `findall` y variable libre | Lógico en 3 de 6 | ★★ |
| Patrones (Strategy/Composite/Template) | Objetos: casi siempre implícitos, pocas veces nombrados | ★★ |
| Errores y efectos (excepción, estado inconsistente) | Objetos en 2–3 | ★★ |

### 8.6 Plantilla para "V/F y justificar" (se repite en todos los paradigmas)
> **[Verdadero/Falso]**. *Porque* [concepto exacto]. *En el código*, [línea/objeto/predicado que lo muestra]. *Por lo tanto* [consecuencia: se puede/no se puede agregar X, no termina, no es inversible, etc.].

Si hay dos soluciones: repetí el esquema para **A** y para **B** (aunque la conclusión sea la misma). Es lo que dice "siempre hablar de ambas soluciones".

### 8.7 Errores que más cuestan puntos (según las consignas)
- Responder **general**: "es mejor porque es más declarativo" sin decir *qué* del código lo hace.
- Escribir código sin decir **el concepto** cuando la consigna pide explicar.
- Dar una solución de Objetos **sin diagrama** cuando lo piden, o con diagrama que no coincide con el código.
- En Lógico: olvidar el **generador** y no mencionar **inversibilidad**.
- En Funcional: dar el tipo **sin justificar** o sin restricciones de typeclass.
- En V/F: responder solo "Verdadero" o "Falso".
