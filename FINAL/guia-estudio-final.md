# Guía de estudio — Final PDP (Funcional + Lógico + Objetos)

> Armada a partir de tus resúmenes de clase y de los ejercicios de parciales que resolviste. Va al hueso: qué es cada concepto, por qué existe, un ejemplo corto y cómo lo toman.
> Condición de aprobación (según los modelos): **≥60% total y ≥50% en cada paradigma**. O sea: no alcanza con ser fuerte en uno solo. Tratá de que los tres estén parejos.
> Después de repasar cada paradigma, mirá la **sección 7**: estructura del examen, qué temas priorizar y la plantilla para justificar.
> Regla de oro de las respuestas: **puntual**. Una respuesta demasiado general es tan mala como una incompleta.

---

## 0. Cómo estudiar esto

1. **Empezá por los glosarios** del principio de Funcional (2) y de Objetos (4): son las definiciones cortas para retener.
2. **Para cada concepto, tapá la definición y decila con tus palabras en 2 líneas.** Si no te sale, leé la sección completa.
3. **Pregunta teórica = definición + para qué sirve + ejemplo corto** (+ comparación, si la piden).
4. **"Justificá"**: afirmá, nombrá el concepto exacto y cerrá con la consecuencia. Tres frases alcanzan (plantilla en 7.3).
5. **Código a mano**: el examen es en papel.
6. **Último repaso**: glosarios, trampas V/F de cada paradigma (2.13, 3.14, 4.15) y la sección 7.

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

> **Cómo leer esta sección**: cada concepto tiene (1) **qué es**, (2) **por qué existe / qué problema resuelve** (el razonamiento, que es lo que piden justificar en el final), (3) un **ejemplo explicado paso a paso** y (4) **cómo aparece en el examen / trampas**. Está armada sobre tus módulos 1 a 7 y los ejercicios de parciales.

### Glosario rápido (para repasar antes de leer el resto)

Definición corta + ejemplo mínimo. El desarrollo completo está en la sección que figura entre paréntesis.

**Bases del paradigma**

| Concepto | Qué es | Ejemplo |
|---|---|---|
| **Transparencia referencial** | Una expresión siempre vale lo mismo; se puede reemplazar por su valor sin cambiar el programa. (2.1) | `tito` siempre es `UnFutbolista [9,10] 47` |
| **Inmutabilidad / sin efecto colateral** | Los datos no se modifican: las funciones devuelven un dato **nuevo**. (2.6) | `meterGoles 2 tito` crea otro futbolista; `tito` queda igual |
| **Declaratividad** | Decir **qué** se quiere y no **cómo** se hace paso a paso. (2.0) | `all esFuerte` en vez de recursividad con caso base |
| **Expresividad** | Qué tan fácil se entiende el código; depende mucho de **los nombres**. Es independiente de la declaratividad. (2.0) | `f h` es declarativa pero poco expresiva |
| **División en subtareas** | Separar una lógica con nombre propio en su propia función, con una sola responsabilidad. (2.12) | `esFuerte` aparte de `aptoParaExpedicion` |

**Funciones**

| Concepto | Qué es | Ejemplo |
|---|---|---|
| **Orden superior** | Función que **recibe** (o devuelve) otra función. (2.8) | `filter esFuerte`, `modificarVida (+ 2)` |
| **Composición** (`.`) | Encadenar funciones: la salida de la de la derecha es la entrada de la de la izquierda. Se lee **de derecha a izquierda**. (2.5) | `(> 2) . length . posiciones` |
| **Aplicación parcial** | Pasarle a una función **menos** parámetros de los que tiene: devuelve una función que espera los que faltan. (2.5) | `filter even`, `jugarDe 4`, `(+ 2)` |
| **Currificación** | En Haskell toda función recibe **un parámetro a la vez**; por eso existe la aplicación parcial. (2.5) | `a -> b -> c` es `a -> (b -> c)` |
| **Sección de operador** | Operador con **un solo lado** entre paréntesis: es una función que espera el lado que falta. | `(> 15)`, `("Explorador " ++)`, `($ y)` |
| **Parámetro oculto** | Si la definición termina en composición, hay un parámetro más que no está escrito: lo que entra a la función de más a la derecha. | `esFan fan = lalala fan . posts` → falta una persona |
| **Eta reducción** | Si el mismo parámetro está al final de los dos lados del `=`, se puede sacar. | `f x = g x` ⇔ `f = g` |
| **Lambda** | Función anónima, definida en el lugar donde se usa. (2.9) | `\x -> x * 2` |
| **`$`** | Aplica una función a un valor; sirve para ahorrar paréntesis. (2.8) | `length $ filter even xs` |
| **`flip`** | Devuelve la misma función con los dos primeros parámetros invertidos. (2.8) | `flip div 10 2` = `div 2 10` |

**Regla de lectura:** la **aplicación** va siempre antes que cualquier operador (incluido el `.`). `f h . g 3` se lee `(f h) . (g 3)`. Por eso, para aplicarle una composición a un valor, hacen falta paréntesis: `(f . g) x`.

**Definir por casos y recorrer**

| Concepto | Qué es | Ejemplo |
|---|---|---|
| **Pattern matching** | Definir por casos según la **forma** del dato, y desarmarlo para ponerle nombre a sus partes. (2.3) | `f [] = ...` / `f (x:xs) = ...` / `(UnFutbolista ps goles)` |
| **Guardas** | Definir por casos según **condiciones** booleanas. (2.3) | `\| salud >= dosis = ...` / `\| otherwise = ...` |
| **Recursividad** | Una función que se llama a sí misma, con un **caso base** que corta. (2.7) | `lalala persona (post:posts) = ... && lalala persona posts` |
| **`map`** | Aplica una función a **cada** elemento; cada resultado es independiente. (2.8) | `map titulo juegos` |
| **`filter`** | Se queda con los elementos que cumplen un criterio. (2.8) | `filter esFuerte grupo` |
| **`all` / `any`** | ¿Todos cumplen? / ¿Alguno cumple? (2.8) | `all (leGusta persona) posts` |
| **`fold`** | Reduce una lista a **un solo valor** con un acumulador. `foldl :: (b -> a -> b)` (acumulador a la izquierda), `foldr :: (a -> b -> b)` (acumulador a la derecha). (2.8) | `foldl (\total g -> total + cuerdas g) 0 guitarras` |
| **`:` vs `++`** | `:` agrega **un elemento adelante** de una lista. `++` junta **dos listas**. | `x : xs` / `xs ++ [x]` (agregar al final) |

**Evaluación diferida (lazy evaluation)** (2.10)

Haskell evalúa **solo lo necesario** y **en el momento en que se necesita**. Por eso se puede trabajar con listas infinitas, **siempre que lo que se pida dependa de una parte finita**.

- Termina: `take 3 (map ($ rosa) mejoras)`, `head listaInfinita`, consultar el `nombre` de un caballero con amuletos infinitos.
- No termina: `sum`, `length`, `foldl`, `elem` de algo que no está, o mostrar la lista entera.
- Mostrar en consola **pide** el resultado: si el resultado contiene algo infinito, se queda mostrando para siempre.

**Datos y tipos**

| Concepto | Qué es | Ejemplo |
|---|---|---|
| **`data` con record** | Define un tipo nuevo con campos. Haskell genera **una función por cada campo** para obtener ese dato. (2.4) | `goles :: Futbolista -> Int` |
| **Actualizar un record** | Crea una **copia** del dato con un campo cambiado. | `post { likes = ... }` |
| **`type`** | Solo un **sinónimo**: un nombre más expresivo para un tipo existente. (2.4) | `type Amuleto = Caballero -> Caballero` |
| **Variable de tipo** | Una letra (`a`, `b`) que representa **cualquier** tipo, incluidas listas y funciones. Las letras de firmas distintas no tienen relación. (2.11) | `(a -> b)` acepta `[x] -> [y]` |
| **Typeclass** | Grupo de tipos que comparten operaciones. Restringe una variable de tipo (va antes del `=>`). (2.11) | `Num` (números), `Ord` (`>`, `<`), `Eq` (`==`), `Integral` (enteros), `Show` (se pueden mostrar) |
| **Polimorfismo paramétrico** | Función que sirve para **todos** los tipos, sin restricción. (2.11) | `length :: [a] -> Int` |
| **Polimorfismo ad-hoc** | Función que sirve para los tipos de un typeclass, y se comporta distinto según el tipo. (2.11) | `(+) :: Num a => a -> a -> a` |
| **Inferencia de tipos** | Deducir el tipo a partir de cómo se usa cada parámetro: copiar el tipo de las funciones conocidas y ver qué lugar ocupa cada uno. (2.11) | `> 10` → `Ord` y `Num` |

**Las funciones no son `Show`**: si en la consola el resultado es una función (por ejemplo, por aplicación parcial, como `meterGoles 3`), da error porque no se puede mostrar. La expresión es válida, el problema es mostrarla.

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
3. **No importa cuándo se evalúa** la expresión: esto es lo que habilita la **evaluación diferida** (sección 2.10).

**Relación con efecto colateral.** Un **efecto colateral** es que una operación cambie algo fuera de su resultado (una variable global, un archivo, un objeto). El efecto rompe la transparencia referencial. En Haskell **no hay efecto**: "modificar" una estructura es devolver una **copia nueva** (ver `cambiarCriterioEstudio` en 2.6).

**Variable: imperativo vs funcional**

| | Imperativo | Funcional |
|---|---|---|
| Qué es | Una **posición de memoria** | Una **incógnita matemática** |
| Para qué sirve | Guardar valores intermedios | Representar un valor desconocido o aún no calculado |
| Reasignar | El valor nuevo pisa al anterior | **No tiene sentido**: `x = x + 1` no es válido (sería una ecuación imposible) |
| `x = 2` y `x = 3` | Dos asignaciones en el tiempo | Dos puntos distintos del dominio |

*Por qué importa*: sin variables mutables **no hay bucles con contador** → el control se hace con **recursividad** y con funciones de orden superior (2.7 y 2.8). El estado, si hace falta, **viaja como parámetro** (2.7).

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

**Pattern matching — qué es.** Es **definir una función por casos según la forma del dato que recibe, y en el mismo paso ponerle nombre a sus partes**. Hace dos cosas:
1. **Elige el caso según la forma**: "¿la lista está vacía o tiene elementos?".
2. **Desarma el dato**: si tiene elementos, al primero lo llama `x` y al resto `xs`.
```haskell
largo []     = 0              -- forma: lista vacía
largo (x:xs) = 1 + largo xs   -- forma: primero + resto (y los nombra)

goles (UnFutbolista posiciones g) = g   -- desarma al futbolista y se queda con los goles
```
**Pattern matching vs guardas**: el pattern matching pregunta **qué forma tiene** el dato (`[]` o `(x:xs)`); las guardas preguntan **si se cumple una condición** (`| edad > 18`).

**Para qué sirve**: el código tiene **la misma forma que el dato** (un caso por cada forma posible), sin preguntar con `if` ni sacar las partes con `head`/`tail`.

**Ojo**: los casos se prueban **de arriba hacia abajo** y se usa el primero que encaja → el más específico va primero (`[]` antes que `_`).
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
- Un `type` también puede darle nombre a un **tipo de función**: `type Mejora = Planta -> Planta` significa "una mejora es una función que transforma una planta". Esto es clave: en este paradigma **las funciones son datos** y se las modela como tales.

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

**Ejemplo completo, como lo usamos en los parciales (plantas):**
```haskell
-- 1. Definir el tipo con sus campos
data Planta = Planta {
  especie     :: String,
  hidratacion :: Number,
  salud       :: Number
} deriving (Show)

-- 2. Crear una planta (los campos van con nombre, en cualquier orden)
rosa :: Planta
rosa = Planta { especie = "Rosa", hidratacion = 50, salud = 80 }

-- 3. Leer un campo: Haskell generó la función hidratacion :: Planta -> Number
--    hidratacion rosa  →  50

-- 4. "Modificar" = crear una copia con un campo cambiado
regar :: Planta -> Planta
regar planta = planta { hidratacion = hidratacion planta + 20 }
--    regar rosa  →  Planta {especie = "Rosa", hidratacion = 70, salud = 80}
--    rosa sigue con hidratacion 50

-- 5. Versión de orden superior: recibe QUÉ hacerle a la hidratación
alterarHidratacion :: (Number -> Number) -> Planta -> Planta
alterarHidratacion f planta = planta { hidratacion = f (hidratacion planta) }
--    alterarHidratacion (/ 2) rosa  →  hidratacion 25

-- 6. También se puede desarmar con pattern matching (por posición)
estaSana :: Planta -> Bool
estaSana (Planta _ _ salud) = salud > 50
```
*Cómo leerlo:* `planta { hidratacion = ... }` se lee "**la misma planta, pero con esta hidratación**". Del lado derecho, `hidratacion planta` es la función generada que lee el valor actual. Los campos que no nombrás quedan iguales.
*Ojo:* `alterarHidratacion f planta{ hidratacion = h } = ...` **no compila**. Para desarmar un record por nombre y a la vez quedarte con la planta entera, se escribe `planta@Planta{ hidratacion = h }`.

**Múltiples constructores**: `data Color = Rojo | Amarillo | Azul` (enumeración). Pattern matching por constructor; `_` para "el resto".

**`deriving (Show, Eq, Ord, Enum)`**: le pide a Haskell que genere esas instancias automáticamente. Sin `Show` no podés imprimir el valor; sin `Eq` no podés compararlo con `==`. Si el `data` tiene un campo que es una **función**, no se puede derivar `Show` ni `Eq` (las funciones no tienen esas instancias — ver 2.11).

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

**Eta reduction.** Si el último parámetro aparece **una sola vez y al final** de los dos lados del `=`, se puede sacar: `f x = g (h x)` ⇒ `f = g . h`, y `f x = g x` ⇒ `f = g`. Funciona porque Haskell está currificado: sin el último argumento, la función sigue esperándolo.

| Situación | ¿Se puede? | Ejemplo |
|---|---|---|
| El parámetro está al final de los dos lados, una sola vez | ✅ | `aptos grupo = (filter esFuerte) grupo` ⇒ `aptos = filter esFuerte` |
| El parámetro aparece **más de una vez** a la derecha | ❌ | `mejoro c e x = c (e x) > c x` |
| El parámetro está **en el medio** de la expresión | ❌ | `aplicar fs x = foldl (flip ($)) x fs` |
| Hay **pattern matching** sobre ese parámetro | ❌ | `largo [] = 0` / `largo (_:xs) = ...` |

Si queda **menos legible**, no conviene aplicarla.

#### Trampa: componer con una sección (error de tipos típico)
El `.` tiene **más precedencia** que `==`, `>`, `+`, etc. Por eso una sección que se compone **va entre paréntesis propios**:

```haskell
data Producto = Producto { nombre :: String, marca :: String }

filter ((== unaMarca) . marca) productos    -- ✅ primero marca, después compara
filter (== unaMarca . marca) productos      -- ❌ se lee (== (unaMarca . marca)): compone un String
filter (== unaMarca) . marca productos      -- ❌ marca recibe la lista entera y devuelve un String,
                                            --    que no es una función: no se puede componer
```

**Cómo justificar el último** (pregunta de final: "¿cuál no compila y por qué?"): la aplicación va antes que la composición, así que primero se evalúa `marca productos`. `marca :: Producto -> String` espera **un** producto y recibe `[Producto]`. Además, el `.` necesita **funciones a los dos lados**, y el resultado sería un `String`.

#### Al mostrar una invocación: cada argumento con el tipo exacto
```haskell
primerosQueCumplen :: (Producto -> Bool) -> [Producto] -> [String]
primerosQueCumplen criterio = map nombre . take 3 . filter criterio

yogurt = Producto { nombre = "yogurt", marca = "treggar" }     -- record con LLAVES

primerosQueCumplen ((== "treggar") . marca) [yogurt, yogurt]   -- ✅ ["yogurt","yogurt"]
primerosQueCumplen (deMarca "treggar") [yogurt]                -- ❌ deMarca "treggar" :: [Producto] -> [Producto],
                                                               --    no Producto -> Bool
```
- **No pongas `a`** si el tipo está fijado: como después se hace `map nombre`, los elementos son `Producto`, y el criterio **tiene** que recibir un `Producto`.
- Usá una variable de tipo solo si la función sirve de verdad para cualquier tipo.

### 2.6 Funciones como datos: transformaciones y "sin efecto colateral"

**Idea.** Como las funciones son valores, se pueden **guardar en listas, pasar como parámetro, devolver** y **modelar con `type`**. Dos patrones aparecen siempre en los finales:

1. **Función-criterio** (`a -> Bool` o `a -> Number`): el comportamiento que *varía* se pasa como dato. En tu apunte, el `Alumno` tiene un campo `criterioEstudio :: Parcial -> Bool` (`estudioso`, `cabulero`, `hijoDelRigor 5`).
2. **Transformación** (`T -> T`, misma entrada y salida): una `Mejora` es `Planta -> Planta`; un `Amuleto` es `Caballero -> Caballero`; `cumplirAnios` o `caminar 10` son `Persona -> Persona`. Como entran y salen del mismo tipo, **se pueden encadenar** con composición o con un `fold`.

**Sin efecto colateral — ejemplo explicado.**
```haskell
cambiarCriterioEstudio nuevoCriterio alumno = alumno { criterioEstudio = nuevoCriterio }
```
No "modifica" al alumno: devuelve **otro** alumno idéntico salvo el criterio. El original queda igual (transparencia referencial).

**Aplicar una lista de transformaciones en cadena**: `aplicarMejoras mejoras planta = foldl (\acum mejora -> mejora acum) planta mejoras`. La planta inicial es el **acumulador** (la semilla); cada mejora recibe el resultado de la anterior. Es el reemplazo funcional del `for` que va pisando una variable.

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

**Qué es.** Una función es de **orden superior** si **recibe una función como parámetro o devuelve una función**. Esto es posible porque en Haskell las funciones son **valores como cualquier otro**: igual que pasás un `Int` o un `Bool`, podés pasar un bloque de comportamiento para que se ejecute **en el momento en que se necesita**.
- `filter even xs`: `filter` es de orden superior (recibe `even`); `even` es de **primer orden** (recibe un número).
- `(.)` también es de orden superior: recibe dos funciones y devuelve otra.
- `modificarVida (+ 2) caballero`: `modificarVida` recibe la función `(+ 2)`, que dice qué hacerle a la vida.

| | Composición (`.`) | Orden superior |
|---|---|---|
| Qué hace | **Construye** una función nueva a partir de otras | **Recibe** una función como parámetro |
| Ejemplo | `palindromo . nombre` (función que dice si el nombre de un cliente es palíndromo) | `filter even [1..10]` |
| Las funciones involucradas | De primer orden | `filter` es de orden superior, `even` no |

#### El problema que resuelve: baja cohesión

Mirá estas tres funciones. Cada una hace **dos cosas a la vez**: recorrer la lista **y** decidir quién entra.
```haskell
clientesPalindromos [] = []
clientesPalindromos (cliente:clientes)
    | (palindromo . nombre) cliente = cliente : clientesPalindromos clientes
    | otherwise                     = clientesPalindromos clientes

clientesQueDeben plata [] = []
clientesQueDeben plata (cliente:clientes)
    | ((> plata) . deuda) cliente = cliente : clientesQueDeben plata clientes
    | otherwise                   = clientesQueDeben plata clientes

clientesConFacturaDe plata [] = []
clientesConFacturaDe plata (cliente:clientes)
    | (elem plata . facturas) cliente = cliente : clientesConFacturaDe plata clientes
    | otherwise                       = clientesConFacturaDe plata clientes
```
El esquema es **idéntico** en las tres (caso base `[]`, caso recursivo con una guarda y un `otherwise`). Lo **único que cambia es la condición**. La solución es separar las dos responsabilidades: el **recorrido** queda fijo en una función y el **criterio** se pasa como **parámetro**. Esa función es `filter`.

**Beneficios que se piden justificar (y el razonamiento de cada uno):**
1. **Cohesión**: antes había *una* función con dos objetivos; ahora hay *dos* funciones con un objetivo cada una: `filter` recorre y filtra, el criterio solo decide si un elemento entra.
2. **Acoplamiento bajo**: `filter` solo conoce el **tipo** `(a -> Bool)`, no cómo está implementado el criterio. Si hay un error en `palindromo`, no hay que tocar `filter`.
3. **Testing más simple**: el criterio se prueba con **un solo cliente**, sin armar una lista.
4. **División del trabajo**: una persona hace `filter` y otras hacen los criterios; solo se ponen de acuerdo en la interfaz `a -> Bool`.
5. **Reutilización**: el mismo `filter` sirve para cualquier criterio (sin copy-paste).
6. **Más declarativo**: no decís el orden de recorrido ni separás cabeza y cola; solo especificás el criterio.

**Escala de declaratividad** (de menos a más): pseudocódigo (índices, memoria dinámica, dos variables de iteración) → recursividad (desaparecen los índices, pero seguís separando cabeza/cola y caso base/recursivo, o sea sabés que se procesa **en orden**) → `filter` (solo el criterio; ni siquiera sabés en qué orden se recorre): **máxima declaratividad**.

---

#### `filter` — seleccionar elementos

**Qué hace.** Se queda **solo con los elementos que cumplen** un criterio. No modifica la lista original: devuelve **otra**.
```haskell
filter :: (a -> Bool) -> [a] -> [a]
filter f []     = []
filter f (x:xs)
    | f x       = x : filter f xs      -- cumple: lo conservo
    | otherwise = filter f xs          -- no cumple: lo descarto
```
> Los **paréntesis** en `(a -> Bool)` son obligatorios en el tipo. Sin ellos, Haskell leería que `filter` recibe **tres** parámetros separados (`a`, `Bool` y `[a]`) en vez de una función y una lista.

*Paso a paso* (`filter even [1,2,3,4]`):
```
filter even [1,2,3,4]
even 1 = False → descarto  → filter even [2,3,4]
even 2 = True  → conservo  → 2 : filter even [3,4]
even 3 = False → descarto  → 2 : filter even [4]
even 4 = True  → conservo  → 2 : 4 : filter even []
                           → 2 : 4 : []  =  [2,4]
```
`filter` **no sabe nada del criterio**: solo sabe que recibe algo de tipo `a -> Bool` y se lo aplica a cada elemento.

*Ejemplos con el dominio de clientes (`filter` + composición + aplicación parcial):*
```haskell
filter ((> 10000) . deuda)      clientes   -- los que deben más de 10.000
filter (palindromo . nombre)    clientes   -- los de nombre palíndromo
filter (elem 500000 . facturas) clientes   -- los que tienen una factura de 500.000
```
Fijate que el criterio es siempre `(algo . accesor)`: el accesor saca el dato del cliente (`deuda`) y la parte aplicada parcialmente decide (`(> 10000)`). Por eso la composición y la aplicación parcial son tan importantes: son lo que construye los criterios.

*Cuando el criterio se usa en varios lugares, se le pone nombre (función auxiliar):*
```haskell
deudaMayorA :: Float -> Cliente -> Bool
deudaMayorA monto = (> monto) . deuda      -- eta reduction: sin el parámetro cliente

filter (deudaMayorA 300) clientes
```
`deudaMayorA 300` es una aplicación parcial: fija el monto y queda esperando el cliente, o sea es justo la función `Cliente -> Bool` que necesita `filter`.

---

#### `map` — transformar elementos

**Qué hace.** Aplica una función a **cada** elemento y devuelve una lista **nueva con los resultados**. Siempre devuelve una lista **del mismo largo**.
```haskell
map :: (a -> b) -> [a] -> [b]
map f []     = []
map f (x:xs) = f x : map f xs
```
`a` y `b` pueden ser **distintos**: `map` puede ser **heterogéneo** (entra una lista de clientes, sale una lista de nombres).

*Paso a paso* (`map (* 2) [1,2,3]`):
```
map (*2) [1,2,3] = (1*2) : map (*2) [2,3]
                 = 2 : (2*2) : map (*2) [3]
                 = 2 : 4 : (3*2) : map (*2) []
                 = 2 : 4 : 6 : []  =  [2,4,6]
```
*Ejemplos:*
```haskell
map (* 2) [1..5]           -- [2,4,6,8,10]
map toUpper "hola"         -- "HOLA"  (import Data.Char; un String es una lista de Char)
map nombre clientes        -- lista de nombres
map deuda clientes         -- lista de deudas
map facturas clientes      -- lista de LISTAS de facturas (a = Cliente, b = [Float])
```
*`filter` vs `map` (la confusión clásica):* `filter` **cambia cuántos** elementos hay y **no cambia cuáles son**; `map` **no cambia cuántos** hay y **cambia cuáles son**.

*Ejemplo — sumar las longitudes de las palabras:*
```haskell
sumarPalabras :: [String] -> Int
sumarPalabras = sum . map length

sumarPalabras ["paradigmas", "rules", "the", "world"]   -- 10 + 5 + 3 + 5 = 23
```
(`map length` convierte la lista de palabras en la lista de sus largos `[10,5,3,5]`; `sum` la reduce a un número. Fijate que la composición **encadena** los dos pasos.)

*Ejemplo — palíndromo ignorando mayúsculas:*
```haskell
tieneNombrePalindromo :: Cliente -> Bool
tieneNombrePalindromo = palindromo . map toLower . nombre
-- 1) nombre saca el String, 2) map toLower lo pasa a minúsculas, 3) palindromo decide
```

**`map` puede devolver una lista de funciones.** Si le pasás una función de **dos** parámetros, cada elemento se aplica **parcialmente** y queda a la espera del segundo:
```haskell
map (+) [1,2,3]          -- [(1+), (2+), (3+)]  → una lista de funciones
map ($ 3) [(+1), (*2)]   -- [4,6]  → le aplica el valor 3 a cada función
```

---

#### `all` y `any` — "¿todos?" y "¿alguno?"

```haskell
all :: (a -> Bool) -> [a] -> Bool
all f = and . map f      -- True si TODOS cumplen

any :: (a -> Bool) -> [a] -> Bool
any f = or . map f       -- True si ALGUNO cumple
```
**El razonamiento de la definición** (se entiende con `map` + `and`/`or`): `map f` **convierte la lista en una lista de Bool** (uno por elemento) y `and`/`or` la **reducen a un solo Bool**.
```
all even [2,4,6]   = and (map even [2,4,6]) = and [True,True,True]  = True
any (> 5) [1,7,3]  = or  (map (> 5) [1,7,3]) = or  [False,True,False] = True
all (> 0) [1..9]   -- True
any (elem 3) [[6..9], [2..4]]   -- True: la segunda lista contiene el 3
any ((> 1000) . deuda) clientes -- ¿algún cliente debe más de 1000?
```
*Casos borde (los preguntan):* `all f []` = **True** (nadie incumple) y `any f []` = **False** (no hay ninguno que cumpla). Es la misma idea de "verdad vacía" que `forall` en Prolog.

*Patrón derivado — `sumaF`:* "sumar un campo de una lista de estructuras":
```haskell
sumaF :: (a -> Float) -> [a] -> Float
sumaF f = sum . map f

sumaF deuda clientes     -- total de deudas
sumaF sueldo empleados   -- total de sueldos
```

---

#### `fold` — reducción (la más difícil de entender, mirala con calma)

**Qué hace.** Combina **todos** los elementos de una lista en **un solo valor**, usando una **operación binaria** que se "intercala" entre los elementos.
```
[4,5,8] con (+)   →  4 + 5 + 8          →  17
[4,5,8] con (*)   →  4 * 5 * 8          →  160
[4,5,8] con max   →  4 `max` 5 `max` 8  →  8
[[1,2],[],[3,4]] con (++)  →  [1,2,3,4]
```
`map` y `filter` devuelven **listas**; `fold` es lo que se usa cuando el resultado es **otra cosa** (un número, un Bool, un juego, una lista armada distinta).

**Sin semilla: `foldl1` y `foldr1`** (la lista tiene que tener **al menos un elemento**; si está vacía **fallan**).
```haskell
sum     = foldl1 (+)
product = foldl1 (*)
maximum = foldl1 max
concat  = foldl1 (++)
```
- `foldl1` asocia a **izquierda**: `((4 + 5) + 8)`. `foldr1` asocia a **derecha**: `(4 + (5 + 8))`.
- Con operaciones **asociativas** (`+`, `*`) da lo mismo. Con las **no asociativas** (`/`, `-`) **da distinto**:
```haskell
foldl1 (/) [8,2,2]   -- (8 / 2) / 2 = 2.0
foldr1 (/) [8,2,2]   --  8 / (2 / 2) = 8.0
```

**Con semilla: `foldl` y `foldr`.** La **semilla** es el valor inicial: se coloca a la **izquierda** (`foldl`) o a la **derecha** (`foldr`) de la lista, y es lo que se devuelve si la lista está **vacía**. Por eso suele ser el **elemento neutro** de la operación (`0` para suma, `1` para producto, `[]` para concatenar).
```haskell
foldl (*) 1 [4,5,8]   -- (((1 * 4) * 5) * 8) = 160
foldr (*) 1 [4,5,8]   -- (4 * (5 * (8 * 1))) = 160

sum     = foldl (+) 0
product = foldl (*) 1
concat  = foldl (++) []
```
> **Los tipos son distintos** (esto importa cuando usás `flip`):
> `foldl :: (b -> a -> b) -> b -> [a] -> b` → la función binaria recibe **primero el acumulador** y después el elemento.
> `foldr :: (a -> b -> b) -> b -> [a] -> b` → la función binaria recibe **primero el elemento** y después el acumulador.

*La diferencia se ve con una operación no asociativa* (`foldl (-) 10 [1,2,3]` vs `foldr (-) 10 [1,2,3]`):
```
foldl (-) 10 [1,2,3] = ((10 - 1) - 2) - 3 = (9 - 2) - 3 = 7 - 3 = 4
foldr (-) 10 [1,2,3] = 1 - (2 - (3 - 10)) = 1 - (2 - (-7)) = 1 - 9 = -8
```

**Usando `fold` con lambdas** (la lambda define cómo se combina el acumulador con cada elemento):
```haskell
-- Suma total de sueldos
foldl (\total empleado -> total + sueldo empleado) 0.0 empleados
-- Lo mismo, más conciso, con composición (en foldr el elemento va primero)
foldr ((+) . sueldo) 0 empleados
-- El empleado que más gana (sin semilla: usa los propios empleados)
foldl1 (\e1 e2 -> if sueldo e1 > sueldo e2 then e1 else e2) empleados
```
*Paso a paso* de la primera, con empleados que ganan 100 y 200: `((0 + 100) + 200) = 300`.

**`fold` es la función "madre": `map` y `length` se pueden definir con `foldr`.**
```haskell
map f  = foldr ((:) . f) []
-- foldr ((:) . (2 *)) [] [4,3,7]  →  8 : (6 : (14 : []))  =  [8,6,14]
--   ((:) . (2*)) x acc = (2*x) : acc   → transforma el elemento y lo agrega adelante del resto

length = foldr incr 0
         where incr _ acc = acc + 1
-- foldr incr 0 [7,8,9]  →  incr 7 (incr 8 (incr 9 0))  →  incr 9 0 = 1 → incr 8 1 = 2 → incr 7 2 = 3
```
Entender esto sirve para ver que `fold` **no es solo para sumar**: es el esquema general de "recorrer una lista y acumular algo".

##### `foldl` vs `foldr` — el razonamiento completo (pregunta de final frecuente)
```haskell
foldr f i []     = i
foldr f i (x:xs) = f x (foldr f i xs)     -- NO es recursivo a la cola

foldl f i []     = i
foldl f i (x:xs) = foldl f (f i x) xs     -- SÍ es recursivo a la cola
```

**¿Qué es la recursividad a la cola (tail recursion)?** Una función es recursiva a la cola cuando la llamada recursiva es **lo último que hace**, sin ninguna operación pendiente después. Si es lo último, el programa **no necesita recordar** en qué estado estaba antes de llamarse: puede descartar el frame actual y reemplazarlo por el nuevo → **memoria constante** sin importar el tamaño de la lista.

*`foldl` — el resultado de cada paso se convierte en la nueva semilla, no queda nada pendiente:*
```
foldl (+) 0 [1,2,3]
foldl (+) 1 [2,3]      -- calculó (0+1)=1 y lo pasa como nueva semilla
foldl (+) 3 [3]        -- calculó (1+2)=3
foldl (+) 6 []         -- calculó (3+3)=6
6                      -- lista vacía: devuelve la semilla
```
*`foldr` — cada llamada queda esperando a la siguiente:*
```
foldr (+) 0 [1,2,3]
1 + (foldr (+) 0 [2,3])        -- la suma espera el resultado de la llamada recursiva
1 + (2 + (foldr (+) 0 [3]))
1 + (2 + (3 + (foldr (+) 0 [])))
1 + (2 + (3 + 0))  →  1 + (2 + 3)  →  1 + 5  →  6
```
Con 10.000 elementos hay 10.000 operaciones pendientes apiladas → puede dar **Stack Overflow** en `foldr`.

**Pero con listas infinitas se invierte la ventaja. ¿Por qué?**
- En `foldl`, el **único lugar donde se devuelve un valor** es el caso base (lista vacía). En el caso recursivo solo se llama a sí mismo. El flujo es siempre `llamada → llamada → … → lista vacía → recién ahí devuelve`: no hay ningún punto intermedio donde pueda decir "ya sé el resultado, paro acá". Con una lista infinita **nunca llega**.
- En `foldr`, `f x` se evalúa **antes** que la llamada recursiva. Si `f x` ya determina el resultado **sin necesitar el segundo argumento**, gracias a la **evaluación diferida** nunca se evalúa `foldr f i xs`.
```haskell
foldr (&&) False (repeat False)   -- False: (&&) False _ = False, no mira el resto → TERMINA
foldl (&&) False (repeat False)   -- necesita llegar a [] y la lista es infinita → NO termina
```
> En una frase: **`foldl` solo puede devolver algo cuando la lista se terminó; `foldr` puede devolver en cualquier paso.**

| | `foldl` | `foldr` |
|---|---|---|
| Asociatividad | Izquierda | Derecha |
| Estado entre llamadas | Lo pasa como nueva semilla | Lo guarda en el stack |
| Operaciones pendientes | Ninguna | Una por elemento |
| Stack Overflow en listas grandes | No | Puede dar |
| Listas infinitas | ✗ Nunca termina | ✓ Puede terminar (lazy evaluation) |
| Conviene cuando | Lista finita y operación que no corta (suma, producto) | Lista posiblemente infinita u operación que puede cortar antes |

##### Aplicar una lista de funciones en cadena: `foldr ($)` y `foldl (flip ($))`
Muy usado en los finales: tenés una **lista de transformaciones** (`Persona -> Persona`, `Planta -> Planta`) y un valor, y querés aplicarlas todas.

- **`foldr ($)`** funciona directo porque `($)` espera **primero la función y después el valor**, que es justo el orden de `foldr` (elemento primero). Aplica **de derecha a izquierda**:
```haskell
foldr ($) 0 [(^6), (2*), (1+)]
-- (^6) $ (2*) $ (1+) $ 0
-- (^6) $ (2*) $ 1        -- (1+) 0 = 1
-- (^6) $ 2               -- (2*) 1 = 2
-- 64                     -- (^6) 2 = 64
```
- **`foldl ($)` da error**: `foldl` pasa **primero la semilla y después el elemento**, o sea `semilla $ función`, que intenta usar el **valor como si fuera función** (`0 $ (1+)`). La solución es **`flip ($)`**, que invierte el orden (primero el valor, después la función). Aplica **de izquierda a derecha**:
```haskell
foldl (flip ($)) 0 [(1+), (2*), (^6)]
-- (1+) a 0 = 1  →  (2*) a 1 = 2  →  (^6) a 2 = 64
```
Dan lo mismo (`64`), pero las funciones están en la lista en **orden inverso**.

*Con `Persona -> Persona`:*
```haskell
foldr ($) persona [cumplirAnios, caminar 10, hacerseAmigoDe "Toby"]
-- aplica de derecha a izquierda: primero hacerseAmigoDe, luego caminar 10, luego cumplirAnios
```
*Lo mismo con una lambda:* `foldl (\plantaAcumulada mejora -> mejora plantaAcumulada) planta mejoras` aplica las mejoras **en el orden de la lista**. La lambda es un `flip ($)` escrito a mano (acumulador primero, función después), y la planta inicial es la **semilla**.

---

#### `flip` — invertir los parámetros

```haskell
flip :: (a -> b -> c) -> b -> a -> c
flip f y x = f x y
```
`flip (-) 1 10` es `10 - 1 = 9` (invierte el orden de los dos primeros parámetros).

**Caso de uso: `flip` como adaptador.** Tenés `haceMasDe :: Ciudad -> Float -> Bool` (primero la ciudad, después la temperatura), pero `filter` necesita una función que reciba **la ciudad al final**:
```haskell
data Ciudad = Ciudad { nombre :: String, tempPromedio :: Float }
haceMasDe ciudad temp = tempPromedio ciudad > temp

filter (haceMasDe ???? 25) ciudades    -- no se puede: el 25 es el segundo parámetro
filter (flip haceMasDe 25) ciudades    -- ✓: flip invierte el orden y el 25 queda fijado
```
`flip haceMasDe 25` es una aplicación parcial de la función invertida: queda esperando la ciudad. `flip` **encaja una función en un contexto sin modificar su definición original** (útil si es de una biblioteca o se usa en otros lugares).

---

#### `$` — aplicación de función

```haskell
($) :: (a -> b) -> a -> b
f $ x = f x
```
Aplica una función a un valor, pero con la **precedencia más baja**: sirve para **evitar paréntesis**.
```haskell
show (head [1,2])              show $ head [1,2]
(take 1 . filter even) [1..10]   take 1 . filter even $ [1..10]
```
Además `($)` es una **función** como cualquier otra, por eso se puede pasar a `foldr`, `map`, etc. (`map ($ 3) fs`, `foldr ($) x fs`).

---

#### Resumen: qué función uso para qué

| Quiero... | Función | Resultado |
|---|---|---|
| Quedarme con algunos elementos | `filter criterio` | Lista (más corta) |
| Transformar todos los elementos | `map f` | Lista (mismo largo) |
| Saber si **todos** / **alguno** cumplen | `all` / `any` | `Bool` |
| Reducir la lista a **un valor** (total, máximo, juego final) | `foldl` / `foldr` (o `foldl1`/`foldr1` sin semilla) | Cualquier tipo |
| Aplicar una lista de funciones a un valor | `foldr ($)` / `foldl (flip ($))` | El valor transformado |
| Adaptar el orden de parámetros | `flip` | Función |

*Combinadas (lo habitual):* "total de deuda de los clientes morosos" = `sum . map deuda . filter ((> 1000) . deuda)`. Se lee de derecha a izquierda: filtro los morosos, tomo sus deudas, las sumo.

**Errores comunes (cuestan puntos):**
- Pasarle a `filter` una función que **no devuelve `Bool`** (o a `map`/`all` un criterio mal armado): fijate siempre en el **tipo** esperado.
- Poner los parámetros de la lambda de `foldl` al revés (en `foldl` es `\acumulador elemento`, en `foldr` es `\elemento acumulador`).
- Usar `foldl1`/`foldr1` o `maximum` sobre una lista que puede estar **vacía** (fallan).
- Usar `foldl` sobre una lista infinita esperando que termine.
- Olvidar los paréntesis en el tipo `(a -> Bool)`.

### 2.9 Lambdas y `where`

**Qué es una lambda.** Una **función anónima**: `\x -> x * x`, `\x y -> x + y`. Se define **en el lugar de uso**, sin nombre. Viene del cálculo lambda (`λx.x*x`; la barra `\` es la letra λ).

```haskell
(\x -> x * x) 2        -- 4
(\x y -> x + y) 2 3    -- 5
(\x y -> x + y) 2      -- devuelve una función (está currificada, admite aplicación parcial)
```

Después de la `\` van los parámetros separados por espacio, y `->` los separa del cuerpo (lo que devuelve).

**Ejemplo descriptivo con `fold`** (total de cuerdas de una lista de guitarras):

```haskell
foldl (\totalCuerdas guitarra -> totalCuerdas + cuerdas guitarra) 0 guitarras
```

- `foldl` necesita una función de tipo `b -> a -> b`: recibe el **acumulador** (`totalCuerdas`, un número) y **un elemento** (`guitarra`), y devuelve el acumulador nuevo.
- Esa función no existe con nombre y no se arma limpio con composición, así que se escribe **en el lugar** como lambda.
- Con `guitarras = [criolla (6 cuerdas), bajo (4), docecuerdas (12)]` y semilla `0`:

```
0  → 0 + 6   = 6
6  → 6 + 4   = 10
10 → 10 + 12 = 22   ← resultado
```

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

**Cuando piden "¿existe algún escenario en el que termine y alguno en el que no?", contestá LOS DOS para cada función.** Truco: *"¿qué necesita **encontrar** para cortar?"*. Si lo encuentra, termina; si no existe en la lista, no termina.

Ejemplo de final (lista infinita de productos):
```haskell
deMarca unaMarca productos = filter ((== unaMarca) . marca) productos
todosSeLlaman unNombre = all ((== unNombre) . nombre)
primerosQueCumplen criterio = map nombre . take 3 . filter criterio
```
> Gracias a la **evaluación diferida**, Haskell solo evalúa lo necesario para obtener el resultado.
> - **deMarca:** sola no termina, porque `filter` necesita recorrer toda la lista. Termina si se usa con algo que pida solo una parte (`head`) y existe algún producto de esa marca.
> - **todosSeLlaman:** termina (`False`) si encuentra un producto con otro nombre. No termina si todos se llaman igual: nunca puede confirmar que todos cumplen.
> - **primerosQueCumplen:** termina si existen al menos 3 productos que cumplen. No termina si hay menos de 3: `filter` sigue buscando el siguiente.

**Resultados posibles**: una función como "¿la lista es creciente?" sobre una lista infinita **puede dar `False`** (encuentra un par que no sube y el `&&` corta), pero **no puede dar `True`**: `True` exigiría comprobar **todos** los elementos y la lista no termina → divergiría.

**Definición recursiva de lista infinita**: `unos = 1 : unos` es válido porque no se construye al definirla, sino a medida que se pide el siguiente elemento.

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

**Cómo inferir un tipo a mano (se pide siempre).**

**La idea.** Haskell ya sabe el tipo de las funciones del lenguaje (`+`, `>`, `map`, `filter`, `head`...). Cuando las usás con tus parámetros, tus parámetros **tienen que encajar** con lo que esas funciones piden. Inferir es preguntarse, parámetro por parámetro: *¿qué tiene que ser esto para que funcione?*

Las preguntas que te hacés siempre:

| Pregunta | Si la respuesta es sí... |
|---|---|
| ¿Se multiplica, se suma, se compara con un número? | es `Num` |
| ¿Se compara con `>`, `<`? | es `Ord` |
| ¿Se compara con `==`? | es `Eq` |
| ¿Está aplicado a algo (`f x`)? | es una **función** `_ -> _` |
| ¿Se pasa a `map`, `filter`, etc.? | **copio el tipo de esa función** y veo qué lugar ocupa |
| ¿Dos cosas se suman o se comparan entre sí? | son del **mismo tipo** (misma letra) |
| ¿No se usa para nada en especial? | cualquier tipo (`a`), sin restricción |

*Ejemplo de final (clase 9):*

```haskell
f x y = (> 10) . head . filter (x y) . map y
```

**¿Cuántos parámetros tiene?** Se ven dos, `x` e `y`. Pero la definición termina en una **composición**: lo de la derecha del `=` es una función que todavía espera algo (la lista que entra al `map`). Entonces hay un **tercer parámetro escondido**, una lista. El tipo va a tener esta forma:

```haskell
f :: (tipo de x) -> (tipo de y) -> (tipo de la lista) -> (resultado)
```

Ahora se va pieza por pieza, **de derecha a izquierda**, porque ese es el orden en que pasan los datos por la composición.

**1) `map y`: ¿qué es `y`?** Se pasa a `map`, así que copio el tipo de `map` y veo qué lugar ocupa:

```haskell
map :: (a -> b) -> [a] -> [b]
map     y          lista
```

- `y` está en el lugar de `(a -> b)` → **`y :: a -> b`**
- la lista está en el lugar de `[a]` → **la lista es `[a]`**
- de acá sale un `[b]`

**2) `filter (x y)`: ¿qué es `x`?** Copio el tipo de `filter`:

```haskell
filter :: (b -> Bool) -> [b] -> [b]
filter    (x y)
```

- A `filter` le llega el `[b]` del paso anterior, entonces el predicado es `b -> Bool`.
- Ese predicado es `x y`, o sea `x` **aplicado** a `y`. Entonces `x` es una función que recibe a `y` (que es `a -> b`) y devuelve el predicado (`b -> Bool`) → **`x :: (a -> b) -> b -> Bool`**
- de acá sale otro `[b]`

**3) `head`: ¿qué sale?** `head :: [b] -> b`. Del `[b]` sale un solo `b`.

**4) `(> 10)`: ¿qué devuelve todo?**
- Al `b` se lo compara con `>` → `b` es **`Ord`**
- y se lo compara con `10`, que es un número → `b` es **`Num`**
- `>` devuelve `Bool` → **el resultado es `Bool`**

**Juntar todo.** Reemplazo cada parte de la forma del principio por lo que encontré, y las restricciones van adelante del `=>`:

```haskell
f :: (Ord b, Num b) => ((a -> b) -> b -> Bool) -> (a -> b) -> [a] -> Bool
--                     ^^^^^^^^^^^^^^^^^^^^^^^    ^^^^^^^^    ^^^    ^^^^
--                     x                          y           lista  resultado
```

**Errores comunes:**
- Olvidarse del parámetro escondido cuando la definición termina en composición.
- Un `> 10` aporta **dos** restricciones: `Ord` por el `>` y `Num` por el `10`.
- Usar letras distintas para cosas que tienen que ser del mismo tipo.
- Olvidarse de los paréntesis cuando un parámetro es una función: `(a -> b)`.

### 2.12 Cómo aparece todo esto en los finales y cómo responder

| Consigna | Cómo responder |
|---|---|
| "Inferí / explicá el tipo de `f`" | Método de 2.11; escribí el tipo final con restricciones y una línea de justificación por parámetro |
| "Definí el tipo `X` en base al modelo" | Mirá **cómo se usa** (¿se aplica a una lista? ¿devuelve algo del mismo tipo?). Si es una función, es un `type` de función |
| "¿Qué conceptos se aplican? ¿dónde? ¿para qué?" | Por cada concepto: **nombre + línea concreta + para qué sirve**. Conceptos: orden superior, composición, aplicación parcial, currificación, pattern matching, guardas, lambdas, `where`/clausura, recursividad, listas por comprensión, lazy evaluation, **división en subtareas** (funciones chicas con una responsabilidad) |
| "Reescribí para que aparezcan los conceptos que faltan" | Extraé el predicado grande a una función con nombre (subtareas), componé/aplicá parcialmente en vez de lambda, pasá lo que varía como parámetro |
| "¿Se puede evaluar con lista infinita?" | Método de 2.10 (qué mira la función, ¿puede cortar?) |
| "¿Se puede conocer el resultado de aplicar **todas** las de una lista infinita? ¿Y cada una por separado?" | **Todas en cadena** (`fold`): no, el resultado depende de la última y no existe. **Cada una por separado** (`map`): sí, cada resultado es independiente y se puede pedir una parte finita (`take n`) |
| "¿Más declarativa? ¿más expresiva?" | Respondé por separado (2.0): declarativa = menos *cómo* (sin recorrido ni acumulador explícito); expresiva = más clara por nombres/estructura |
| "¿Es de orden superior? ¿usa aplicación parcial?" | Mostrá **la parte del código** (qué función recibe otra función; qué función se aplicó con menos argumentos) |
| "Mejorá esta función" | Buscar: guarda que devuelve `True`/`False`, lambda innecesaria, recursión que es un `filter`/`map`/`fold`, repetición de lógica, parámetro que se puede sacar (eta reduction) |

**Sintaxis que aparece en los enunciados:**
- **Record update**: `planta { hidratacion = 70 }` crea una **copia** con ese campo cambiado.
- **Secciones**: `(/ 2)`, `(+ 20)`, `(> 15)`, `("Explorador " ++)`. **Ojo**: `(- 1)` es el número −1, no una sección; se usa `subtract 1`.
- **`Number`** en los enunciados es un número genérico (biblioteca de la cátedra).
- **`:` vs `++`**: `x : lista` agrega **un elemento adelante**; `lista ++ [x]` junta **dos listas** (así se agrega al final).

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

> **Cómo leer esta sección**: igual que Funcional: (1) **qué es**, (2) **por qué existe / razonamiento**, (3) **ejemplo explicado**, (4) **cómo aparece en el examen / trampas**. Armada sobre tus clases 12 a 17 (incluye PlUnit) y los ejercicios de parciales.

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

*Por qué a veces un individuo se escribe como hecho aunque no participe de nada:* si `persona/1` se dedujera de `programa/2`, alguien que no programa ningún lenguaje **no existiría** en las consultas. Ese conocimiento **no se deduce de ningún otro hecho**, así que **debe estar escrito** (`persona(juan).`). *Idea:* un individuo existe en el universo solo si aparece en algún hecho.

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
**Lo que cambia es la pregunta que le llega al `not`** (no hay "memoria": ligada = la variable ya tiene un valor, y Prolog la reemplaza por él):

| | Le llega al `not` | Pregunta real | Resultado |
|---|---|---|---|
| **Con generador** (ligada) | `not(programa(juan, javascript))` | "¿**juan** no programa JS?" | Se pregunta **persona por persona** → da juan, luz |
| **Sin generador** (libre) | `not(programa(Persona, javascript))` | "¿**nadie** programa JS?" | Encuentra a ana → `false`, no da a nadie |

*Ojo:* `programa(P, _)` propone a cada persona **una vez por lenguaje** (ana dos veces). Al `not` le llega solo el nombre, así que la pregunta se repite igual; si alguien que cumple programa dos lenguajes, **sale repetido** → generador de personas (`persona(P)`) o `distinct`.

**Por qué hace falta (el razonamiento):** `not` solo puede decir "no se puede probar"; para dar **todos** los individuos que **no** cumplen algo, primero tiene que saber **de qué universo** hay que elegirlos. Por universo cerrado no puede inferir "todo lo que no cumple" sin conocer el universo completo.

**Cómo responder "analizá la inversibilidad de X":**
1. Decí **respecto de qué argumento** se pierde.
2. Explicá **por qué**: *"la variable no está ligada al llegar al `forall`/`not`/`is`"*.
3. Agregá el **generador antes** (si no existe uno, **definilo**: por extensión `persona(bart).` o por comprensión `persona(P) :- padre(P, _).`).
4. Mostrá una **consulta existencial** con el resultado esperado.

*Matiz de diseño (en `findall`):* **la forma de generar cambia el resultado**: con `persona(Padre)` como generador `cantidadDeHijos(bart, N)` da `0`; con `padre(Padre, _)` da `false` (bart ni entra en el universo). Es una **decisión de diseño**; un `0` se considera más "saludable" que un `false`.

### 3.7 Individuos compuestos: listas y functores

**Listas.** `[]`, `[H|T]`, `[a, b, c]`. Pattern matching `[X|Xs]` (cabeza y cola; la cola es **siempre una lista**). Predicados útiles (en todos, **el resultado va al final**, salvo `member`, `nth0` y `nth1`):

| Predicado | Parámetros | Ejemplo | Resultado |
|---|---|---|---|
| `length/2` | (Lista, Cantidad) | `length([a, b, c], N)` | `N = 3` |
| `member/2` | (Elemento, Lista) | `member(b, [a, b, c])` / `member(X, [a, b, c])` | `true` / `X = a ; X = b ; X = c` |
| `append/3` | (Lista1, Lista2, Juntas) | `append([1, 2], [3, 4], L)` | `L = [1, 2, 3, 4]` |
| `nth0/3` | (Posición, Lista, Elemento), **cuenta desde 0** | `nth0(0, [a, b, c], E)` | `E = a` |
| `nth1/3` | (Posición, Lista, Elemento), **cuenta desde 1** | `nth1(1, [a, b, c], E)` | `E = a` |
| `last/2` | (Lista, Último) | `last([a, b, c], U)` | `U = c` |
| `reverse/2` | (Lista, Invertida) | `reverse([1, 2, 3], R)` | `R = [3, 2, 1]` |
| `sumlist/2` | (ListaDeNúmeros, Suma) | `sumlist([1, 2, 3], S)` | `S = 6` |
| `max_list/2` / `min_list/2` | (ListaDeNúmeros, Máximo/Mínimo) | `max_list([4, 9, 2], M)` | `M = 9` |

*Uso típico:* `findall` arma la lista y después se le aplica uno de estos: `findall(P, precio(_, P), Precios), sumlist(Precios, Total)`. Usalos con la **lista ya ligada** (si no, no tienen datos sobre los que trabajar); `member` con la lista ligada **sí es generador** (va devolviendo cada elemento).
- **No son inversibles todos sus argumentos**: `length(L, 3)` con `L` libre o `member(6, Lista)` con `Lista` libre no tienen un universo acotable.
- **`member/2` es inversible en el primer argumento** (con la lista ligada devuelve cada elemento).

**Functores — qué son.** Un **término compuesto**: un nombre + argumentos (`piso(triangulo, guardia)`). Se identifica por **functor/aridad** (`piso/2`).
- **NO es un predicado**: no se consulta, no es verdadero ni falso; es un **dato** (individuo compuesto). Lo único que los distingue de un predicado es **la posición**: lo de afuera se demuestra, lo de adentro es información.
- **NO es una función**: no calcula ni devuelve nada, **agrupa** información que va junta.
- **Mismo nombre, dos roles**: `bebida(vino)` (átomo `vino/0`) vs `toma(ana, vino(malbec, 2020))` (functor `vino/2`). Prolog no se confunde, los distingue por aridad.

**Para qué sirven:**
1. **Filtrado gratis por unificación**: `toma(Quien, vino(malbec, _))` solo unifica con vinos malbec; lo hace el motor, no lo programás.
2. **Polimorfismo** (predicado paraguas): un único `toma/2` sirve para todos los tipos de bebida (`toma(ana, Bebida)` da todas), y el **pattern matching distingue el tipo solo cuando hace falta**. Con predicados separados (`tomaVino/3`, `tomaCerveza/3`) harían falta varias consultas y juntar listas → **más indirección**.
3. **Mantener junta la identidad**: si el nombre solo no identifica al individuo (una *patada a la cabeza* no es una *patada a la pierna*), separar las partes en dos predicados **pierde información**: ya no se sabe qué zona va con cada persona.

> **Frase modelo**: *el functor mantiene junta la información que identifica al individuo y a la vez deja un único predicado consultable de forma polimórfica.*

**Cómo escribir un predicado polimórfico (ejemplo de parcial: bebidas).** Base: `toma(juan, coca).`, `toma(juan, vino(malbec, 3)).`, `toma(gisela, cerveza(ipa, 52, 7)).` (la cerveza tiene variedad, amargor y % de alcohol; el vino siempre tiene alcohol).

Si arrancás con `tieneAlcohol(Bebida)` y no sabés cómo seguir: **en lugar de `Bebida`, escribí cada forma de bebida, una cláusula por cada una.**
1. ¿Qué formas puede tener una bebida? → `cerveza(...)`, `vino(...)`, `coca`.
2. Para cada una, ¿tiene alcohol?
   - **Depende de algo** → regla con condición.
   - **Siempre** → hecho.
   - **Nunca** → no se escribe (universo cerrado).
```prolog
tieneAlcohol(cerveza(_, _, Alcohol)) :- Alcohol > 0.   % depende
tieneAlcohol(vino(_, _)).                              % siempre
                                                       % coca: nunca → no se escribe
```

Y se usa **sin saber qué tipo de bebida es** (ahí está el polimorfismo):
```prolog
persona(Persona) :- distinct(Persona, toma(Persona, _)).    % generador sin repetidos

tieneProblemas(Persona) :-                                  % todo lo que toma tiene alcohol
    persona(Persona),
    forall(toma(Persona, Bebida), tieneAlcohol(Bebida)).
```
- *Si se agrega una bebida nueva con alcohol*, se **agrega** una cláusula de `tieneAlcohol`; `tieneProblemas` no se toca.
- *La versión que te dan en el parcial para criticar* hacía un `findall` para cervezas con alcohol, otro para vinos y otro para todas, y comparaba las cantidades con `CTs is CCs + CVs`. **No es inversible**: no tiene generador, así que el `findall` mezcla a todas las personas, y una persona que no está en la base da `true` (`0 is 0 + 0`). **No es declarativa**: cuenta en lugar de decir "todo lo que toma tiene alcohol", que es un `forall`. **No es polimórfica**: trata cada tipo en un `findall` distinto.
- *Detalle de `is`*: si la izquierda ya está **ligada**, `is` no asigna, **compara** (`2 is 0 + 1` → `false`).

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

**Cómo identificar cada parte:** **condición = qué recorrés ("todos los ___"); consecuencia = qué le exigís a cada uno.** Truco: reescribí el enunciado como *"**Para cada** [condición], **tiene que** [consecuencia]"*.

| Enunciado | "Para cada..." | "...tiene que..." | `forall` |
|---|---|---|---|
| "Todos los lenguajes que programa son difíciles" | lenguaje que programa | ser difícil | `forall(programa(P, L), esDificil(L))` |
| "Aprobó todas las materias del año" | materia del año | estar aprobada | `forall(materia(M, Anio), aprobo(A, M))` |
| "A Fan le gustan todos los posts de Usuario" | post del usuario | gustarle a Fan | `forall(post(Usuario, Post), meGusta(Fan, Post))` |

- *Pista:* la condición suele ser un **hecho de la base** (genera los casos); la consecuencia, la **propiedad** que se verifica.
- *Control:* leelo en voz alta. Si al darlo vuelta suena raro, están invertidas: *"para cada lenguaje difícil, lo programa"* dice otra cosa (que programa **todos** los difíciles).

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

Consecuencias típicas: *"todos los jugadores del equipo están lesionados"* es **verdadero** para un equipo **sin jugadores**; *"todas las materias del año están aprobadas"* es **verdadero** para un año **sin materias**; *"pasó todas las pruebas"* es verdadero para una pieza **que no fue testeada**. Se arregla agregando un generador que **obligue a que el individuo exista** (`anio(Anio)`, `testeo(Pieza, _)`) o una condición que pida al menos un caso (ojo: puede reintroducir repetidos → `distinct`).

**"Pasarse de rosca"**: si además generás `Materia` **antes** del `forall` (`materia(Materia, Anio), forall(materia(Materia, Anio), ...)`), el `forall` se queda **sin variables libres**: el universo pasa a ser una sola materia concreta y equivale a decir "aprobó **alguna**", no "todas". Hay que dejar **exactamente** la variable que corresponde cuantificar libre, **ni una más**.

**Mal uso frecuente:** `aproboTodas(A, Anio) :- alumno(A), materia(M, Anio), aprobo(A, M).` **no** dice "aprobó todas": dice "**aprobó alguna**" y además repite al alumno por cada materia aprobada. *Un objetivo se satisface una vez por cada forma de demostrarlo: nunca "mira todas juntas".* Para "todas" hace falta `forall`.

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

**Las tres formas de cuantificar** (se ven juntas en casi todos los ejercicios):

| El enunciado dice... | Herramienta | Ejemplo |
|---|---|---|
| "**existe alguno**" | Un objetivo común (puede repetir soluciones) | `programa(P, L), esDificil(L)` |
| "**ninguno**" | `not` sobre la existencia (con generador antes) | `not((programa(P, L), esDificil(L)))` |
| "**todos**" | `forall` | `forall(programa(P, L), esDificil(L))` |

**Variables del `forall`: cuál va ligada y cuál no.** Traducí el enunciado a *"Existe **[lo fijo]** tal que, para todo **[lo que se recorre]**, se cumple **[la verificación]**"*.
- **Lo fijo** ("una misma persona", "el usuario", "el alumno") se **liga antes** del `forall`, con un generador. Si aparece por primera vez **adentro**, se busca de nuevo en cada vuelta y **puede ser distinto en cada una**.
- **Lo que se recorre** ("todos los posts", "todas las materias") va **libre** en la primera parte del `forall`.
- *Ejemplo:* "un usuario tiene fans si **una misma persona** le dio me gusta a **todos** sus posts":
```prolog
tieneFans(Usuario) :-
    post(Usuario, _),                                   % liga Usuario (y exige que tenga posts)
    meGusta(Fan, _),                                    % liga Fan: la MISMA persona en todas las vueltas
    forall(post(Usuario, Post), meGusta(Fan, Post)).    % recorre Post
```

**Elegir bien el generador.** Tiene que proponer **cada individuo una vez** y no dejar a nadie afuera:
- `persona(P)` genera **personas** (una vez cada una).
- `programa(P, _)` genera **pares persona-lenguaje**: la misma persona sale **una vez por cada lenguaje** (repetidos), y quien no programa nada **no aparece**.

**`forall` no repite; lo existencial sí.** `forall` revisa todos los casos internamente y se satisface **a lo sumo una vez**. Una condición existencial escrita como objetivo común se satisface **una vez por cada forma de demostrarla** → si el predicado devuelve repetidos, el problema está en lo existencial (se arregla con `distinct`).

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
`distinct(Testigo, Objetivo)` deja pasar `Objetivo` **una sola vez por cada valor distinto de `Testigo`**. *El testigo debe ser aquello que **no querés que se repita en la respuesta*** (si el predicado devuelve personas, el testigo es la persona; si usás otro, puede volver a duplicar cuando haya dos casos distintos). **Cuándo usarlo:** cuando hay no determinismo real que duplica la respuesta (por ejemplo, una persona que programa 3 lenguajes difíciles y se demuestra 3 veces). **Cuándo no:** si con los datos reales no hay duplicación (un *choicepoint* **no es** una solución repetida): agregarlo es ruido.

> **Idea clave:** *un objetivo **no devuelve `true`**: se satisface tantas veces como formas haya de demostrarlo.* Por eso un predicado puede devolver al mismo individuo **varias veces**. Se detecta **solo** probando en modo **inversible** (`findall(L, pred(L), Ls)`), nunca con una consulta puntual.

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
- **Hechos vs reglas**: hecho = conocimiento que **no se deduce de nada**; regla = todo lo que se puede inferir. Guardar como hecho algo deducible es **redundancia** → **inconsistencias** (si cambia el dato del que se deduce y el hecho quedó escrito a mano, la base se contradice; con la regla, se recalcula sola).
- **Dato repetido en cada hecho** (como la categoría de un producto repetida en cada `venta/3`): ponerlo **una sola vez** en `producto/2` evita la inconsistencia.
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

### 3.13 Cómo aparece todo esto en el final y cómo responder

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
| "Relación simétrica" (la base guarda un solo orden) | **Dos cláusulas**, una por orden: `aliados(A, B) :- tratado(A, B).` y `aliados(A, B) :- tratado(B, A).` Es inversible porque los hechos ligan las dos variables. **Nunca** `aliados(A, B) :- aliados(B, A).` (loop infinito) |
| "Al menos N **distintos**" | `findall` + `length`, con `distinct` adentro para no contar dos veces al mismo, y con generador antes para que el `findall` no mezcle |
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
- **"Si un predicado no es inversible está mal."** No necesariamente: `is/2` y las comparaciones **no pueden** serlo; lo importante es **saber respecto de qué** y cómo se arregla (generador). (3.6)
- **"En lógico se puede definir el OR dentro de una regla con una coma."** Falso: la coma es **AND**; el OR son **dos cláusulas**. (3.4)
- **"`findall` + `member` está siempre mal."** Es un *smell* típico, pero tiene excepciones legítimas (dominio ya en lista, recursivos). (3.11)
- **"Los hechos negativos hay que declararlos."** Falso: por **universo cerrado** no se escriben. (3.3)

---

## 4. OBJETOS (Wollok)

> **Cómo leer esta sección**: igual que las anteriores: (1) **qué es**, (2) **por qué existe / razonamiento**, (3) **ejemplo explicado**, (4) **cómo aparece en el examen / trampas**. Armada sobre tus clases 21 a 27 y los ejercicios de parciales.

### Glosario rápido de Objetos (para repasar antes de leer el resto)

Definición corta + ejemplo mínimo. El desarrollo completo está en la sección entre paréntesis.

**Conceptos base**

| Concepto | Qué es | Ejemplo |
|---|---|---|
| **Objeto** | Algo que **sabe hacer cosas** (métodos) y **recuerda cosas** (atributos). (4.0) | `pepita` sabe volar y recuerda su energía |
| **Mensaje** | Lo que le **pedís** a un objeto. Es el **qué**. (4.1) | `pepita.volar(10)` |
| **Método** | El **código** con el que el objeto responde un mensaje. Es el **cómo**. (4.1) | `method volar(km) { energia -= km }` |
| **Interfaz** | El conjunto de mensajes que un objeto **entiende**. (4.1) | `pepita` entiende `volar`, `comer`, `energia` |
| **Encapsulamiento** | El objeto resuelve lo suyo y quien lo usa no necesita saber cómo. (4.1) | Le pedís `cuenta.extraer(100)`, no le tocás el saldo |
| **Delegación** | Pedirle a otro objeto lo que **él** sabe, en vez de hacerlo vos con sus datos. (4.9) | `grupo.puedeVerlo(alguien)` y no `grupo.miembros().contains(alguien)` |
| **Estado** | Los atributos de un objeto: lo que recuerda. (4.2) | `var energia = 100` |
| **Identidad** | Cada objeto es **él mismo** y ningún otro, aunque otro tenga los mismos datos. (4.6) | Dos libros con el mismo título son dos objetos distintos |
| **Polimorfismo** | Objetos distintos entienden **el mismo mensaje**, y quien lo manda **no necesita saber cuál es**. (4.3) | `empleado.sueldo()` sirve para `galvan` y para `baigorria` |
| **Abierto/cerrado** | Agregar un caso nuevo = **crear** algo, no **modificar** lo que ya existe. | Un tipo de post nuevo = una clase nueva, sin tocar `Post` |

**Clases, objetos y herencia**

| Concepto | Qué es | Ejemplo |
|---|---|---|
| **Clase** | **Molde** para crear varios objetos con el mismo comportamiento. (4.5) | `class Libro { ... }` |
| **Instancia** | Un objeto creado a partir de una clase, con **sus propios valores**. (4.5) | `new Libro(precio = 500)` |
| **wko** (objeto bien conocido) | Un objeto **único**, con nombre, que se escribe directamente. Sin `new`. (4.5) | `object pepita { ... }` |
| **Herencia** | Una clase **es un** caso particular de otra, y hereda su comportamiento. Es fija: un objeto no cambia de clase. (4.7) | `class Petrel inherits Ave` |
| **`override`** | La subclase **redefine** un método heredado. (4.7) | `override method volar(km) { ... }` |
| **`self`** | El objeto que está ejecutando el método (el receptor). (4.7) | `self.volar(1)` |
| **`super`** | Ejecutar la versión del método **de la superclase**. (4.7) | `super(km)` adentro de un `override` |
| **Clase abstracta** | Superclase que **no se instancia**: solo agrupa lo común. (4.7) | Nunca hacés `new Ave()` |
| **Composición** | Un objeto **tiene** a otro y le delega. Se puede **cambiar** en cualquier momento. (4.8) | `post.tipoDePublicacion(publico)` |
| **Herencia vs. composición** | "**Es un**" y no cambia → herencia. "**Tiene un**" o puede cambiar → composición. (4.8) | La disciplina del pesista cambia → composición |

**Patrones** (4.10)

| Patrón | Qué es | Se reconoce cuando el enunciado dice... |
|---|---|---|
| **Strategy** | Un objeto **delega** una decisión en otro objeto **intercambiable** (composición). | "cada uno decide distinto", "puede cambiar", "se agregan nuevos criterios" |
| **Template Method** | La superclase arma el algoritmo y deja **un paso** para que cada subclase lo complete (herencia). | "todos hacen X **y además** algo propio" |
| **Composite** | Algo que **contiene cosas de su mismo tipo**, y se trata igual a lo simple y a lo compuesto. | "un grupo de tareas es una tarea", "carpetas con carpetas" |

### Sintaxis de Wollok que se pregunta

#### `method ... = ...` vs. `method ... { ... }`

Son **dos formas de escribir el cuerpo** de un método:

```wollok
object pepita {
  var energia = 100

  method energia() = energia                 // con =  → una sola expresión, devuelve su valor
  method estaCansada() = energia < 20        // con =  → pregunta

  method volar(km) { energia = energia - km }   // con {} → acción, no devuelve nada

  method energiaDespuesDeVolar(km) {         // con {} y return → varias líneas que devuelven algo
    const gasto = km * 2
    return energia - gasto
  }
}
```

| Forma | Qué hace | Cuándo se usa |
|---|---|---|
| `method x() = expresion` | **Devuelve** el valor de la expresión. No hace falta `return`. | **Preguntas**: calcular o consultar algo |
| `method x() { ... }` | Ejecuta las líneas. **No devuelve nada**, salvo que pongas `return`. | **Acciones**: cambiar estado (efecto) |
| `method x() { ...  return algo }` | Varias líneas y después devuelve algo. | Preguntas que necesitan pasos intermedios |

**Regla para recordar:** `=` es "**esto vale...**" (una pregunta); `{}` es "**hacé esto**" (una acción). Error típico: poner llaves y olvidarse el `return`, y el método devuelve vacío.

#### `var` / `const` / `property`

```wollok
class Ave {
  var energia = 100              // atributo que puede cambiar, sin acceso desde afuera
  const nombre                   // atributo fijo (se le da valor en el new)
  var property edad = 0          // genera edad() (getter) y edad(nueva) (setter)
  const property especie         // genera solo especie() (getter)
}
```

| Declaración | ¿Se puede reasignar? | ¿Qué mensajes genera? |
|---|---|---|
| `var x` | Sí | Ninguno: solo se usa adentro |
| `const x` | No | Ninguno |
| `var property x` | Sí | `x()` para consultar y `x(nuevo)` para cambiar |
| `const property x` | No | Solo `x()` para consultar |

Ojo: `property` es solo para **atributos**, no se usa adentro de un método. Y `const` fija **la referencia**, no el objeto: una lista `const` puede recibir `add`.

#### Crear objetos

```wollok
object pepita { ... }                            // wko: ya existe, no se hace new
class Libro { const precio }                     // clase: es un molde
const libro = new Libro(precio = 500)            // instancia: new + valores con nombre
```

#### Bloques (las "lambdas" de Wollok)

```wollok
libros.filter({ libro => libro.esCaro() })      // devuelve otra lista con los caros
libros.map({ libro => libro.precio() })         // devuelve la lista de precios
libros.sum({ libro => libro.precio() })         // suma los precios
libros.all({ libro => libro.esCaro() })         // ¿todos son caros?
libros.forEach({ libro => libro.aumentar(10) }) // acción sobre cada uno (efecto)
amigos.flatMap({ amigo => amigo.posts() })      // map + juntar todo en una sola lista
```

`filter`, `map`, `sum`, `all`, `any` **preguntan** (no cambian nada). `forEach` es para **acciones**.

### Diagramas para estudiar (con las convenciones de la cátedra)

Cada caja tiene **tres partes**: nombre, atributos y métodos.

```
┌──────────────────┐
│ Libro            │   ← nombre
├──────────────────┤
│ precio           │   ← atributos
├──────────────────┤
│ esCaro()         │   ← métodos
│ aumentar(monto)  │
└──────────────────┘
```

**Las tres flechas:**

```
Herencia ("es un")              Asociación ("tiene", lo guarda)     Usa (no lo guarda)
triángulo hacia la superclase   línea llena + atributo + 1 o *      línea punteada

    ┌───────┐                   ┌─────────┐ posts *  ┌──────┐       ┌──────┐     ┌──────────┐
    │  Ave  │                   │ Persona │─────────▶│ Post │       │ Club │┄┄┄┄▶│ Comision │
    └───△───┘                   └─────────┘          └──────┘       └──────┘ usa └──────────┘
        │                       (var posts = [])                    (la recibe por parámetro)
   ┌────┴────┐
   │ Petrel  │
   └─────────┘
(class Petrel inherits Ave)
```

- **`1`** si el atributo guarda **un** objeto (`const autor`). **`*`** si guarda **una colección** (`const posts = []`). El `*` es lo que dice "es una lista".
- **Las flechas unen objetos/clases, nunca métodos.** Que `estaLibre` le mande `ocupaFecha` a los eventos **no se dibuja**: es consecuencia de que el calendario los conoce.
- **¿Asociación o "usa"?** Preguntá: **¿lo guarda en un atributo?** Sí → asociación (línea llena). No, solo le habla → usa (punteada). Casos de "usa":
  - le llega por **parámetro** y no lo guarda;
  - lo **crea** en un método y no lo guarda;
  - le habla a un **wko por su nombre** (`feriados.fechas()`), sin tenerlo en un atributo.
- Ojo: si llega por parámetro pero **termina guardado** (`eventos.add(evento)`), es **asociación**. Importa si se queda, no cómo llega.
- Los **wko** se dibujan marcados como `(wko)`. Las **instancias** (como `const libro = new Libro(...)`) **no** van.

**Strategy** (composición: el objeto **tiene** una estrategia intercambiable):

```
┌──────────────────┐ criterio 1 ┌───────────────────┐
│ Alumno           │───────────▶│ estudiaPara(p, a) │ (interfaz común)
├──────────────────┤            └─────────▲─────────┘
│ criterio         │            ┌─────────┼──────────┐
├──────────────────┤       ┌────┴─────┐ ┌─┴────┐ ┌───┴──────────┐
│ estudiaPara(p)   │       │estudioso │ │ vago │ │ hijoDelRigor │
└──────────────────┘       │ (wko)    │ │(wko) │ │ (wko)        │
                           └──────────┘ └──────┘ └──────────────┘
 Nota — Strategy: Alumno delega en su criterio, que se puede cambiar.
```

**Template Method** (herencia: la superclase arma el algoritmo y deja un hueco):

```
┌──────────────────────────────┐
│ Contenido                    │   esInteresante() = presupuesto > 5M
├──────────────────────────────┤                     && self.cumpleCriterio()
│ presupuesto                  │
├──────────────────────────────┤
│ esInteresante()              │   ← template method (concreto)
│ cumpleCriterio()  (abstracto)│   ← el hueco (va en cursiva)
└──────────────△───────────────┘
        ┌──────┴───────┐
┌───────┴──────┐ ┌─────┴────────┐
│ Serie        │ │ Pelicula     │
├──────────────┤ ├──────────────┤
│ temporadas   │ │ anioEstreno  │
├──────────────┤ ├──────────────┤
│ cumpleCri... │ │ cumpleCri... │   ← cada una completa el hueco
└──────────────┘ └──────────────┘
```

**Composite** (la rama **contiene** cosas de su mismo tipo):

```
              ┌───────────────┐
              │ Tarea         │◀────────────┐
              ├───────────────┤             │ subtareas *
              │ costoTotal()  │             │
              └───────△───────┘             │
           ┌──────────┴───────────┐         │
   ┌───────┴───────┐      ┌───────┴─────────┴┐
   │ TareaSimple   │      │ TareaCompuesta   │
   ├───────────────┤      ├──────────────────┤
   │ tiempo        │      │ subtareas        │
   └───────────────┘      └──────────────────┘
 Nota — Composite: la flecha que vuelve a Tarea es lo que permite anidar.
```

**Ejemplo completo de parcial: posts y muro (Strategy con interfaz común)**

```
┌──────────────────────┐   amigos *
│ Persona              │◀──────────┐
├──────────────────────┤           │
│ amigos               │───────────┘
│ posts                │
├──────────────────────┤   posts *    ┌──────────────────────┐
│ postsDelMuro()       │─────────────▶│ Post                 │
│ postsDeAmigos()      │              ├──────────────────────┤
│ esAmigoDe(alguien)   │◀─────────────│ autor                │
│ cantidadDeAmigos()   │   autor 1    │ tipoDePublicacion    │
└──────────────────────┘              ├──────────────────────┤
           ▲                          │ puedeVerlo(alguien)  │
           │ miembros *               └──────────┬───────────┘
┌──────────┴───────────┐                         │ tipoDePublicacion 1
│ Grupo                │                         ▼
├──────────────────────┤          ┌─────────────────────────────┐
│ miembros             │          │ puedeVerlo(alguien, post)   │ (interfaz común)
│ esPublico            │          └──────────────▲──────────────┘
├──────────────────────┤      ┌─────────────┬────┴─────────┬────────────────┐
│ puedeVerlo(alguien)  │ ┌────┴────┐ ┌──────┴─────┐ ┌──────┴─────┐ ┌────────┴────────┐
└──────────────────────┘ │ publico │ │ Grupal     │ │ soloAmigos │ │ Anuncio         │
           ▲             │ (wko)   │ ├────────────┤ │ (wko)      │ ├─────────────────┤
           │ grupo 1     └─────────┘ │ grupo      │ └──────▲─────┘ │ valorPagado     │
           └─────────────────────────┤            │        ┆ usa   ├─────────────────┤
                                     └────────────┘        └┄┄┄┄┄┄┄┤ estaBienPago(a) │
                                                                   └─────────────────┘

 Nota — Strategy: Post delega puedeVerlo en su tipoDePublicacion,
 que es intercambiable (se cambia con post.tipoDePublicacion(...)).
```

- **El Strategy está en tres cosas**: la flecha `tipoDePublicacion 1` (el post **tiene** su tipo), la caja con el **mensaje común** y las estrategias colgando de ella.
- `publico` y `soloAmigos` son **wko** (sin estado); `Grupal` y `Anuncio` son **clases** (cada uno tiene su `grupo` / `valorPagado`).
- `Anuncio` **usa** a `soloAmigos` (punteada): le pregunta, pero no lo guarda.
- En vez de la caja de interfaz común se puede usar una **superclase abstracta** (`«abstract»` o en cursiva) con el mensaje común y las estrategias heredando: las dos formas están bien.

**Ejemplo completo de final: calendario (preguntar el tipo vs. delegar)**

Enunciado: una fecha está libre si ningún evento de día completo la ocupa; los recordatorios no generan conflicto. Hay que agregar eventos de varios días.

Código dado (el que se critica):
```wollok
class Calendario {
  var eventos
  method estaLibre(fecha) = eventos.all({ evento =>
    evento.esRecordatorio() or (not evento.esRecordatorio() and evento.fecha() != fecha) })
}
class EventoDiaCompleto { var property fecha   method esRecordatorio() { return false } }
class Recordatorio { method esRecordatorio() { return true } }
```
- **"Hace falta una superclase Evento para que sean polimórficos" → Falso.** En Wollok alcanza con entender los mismos mensajes. La superclase serviría para **reutilizar código**, no para lograr el polimorfismo.
- **"Se puede agregar un evento de varios días sin tocar Calendario" → Falso.** `Calendario` pregunta **qué tipo es** cada evento (`esRecordatorio()`) y decide él con `fecha()`. La responsabilidad de saber si un evento ocupa una fecha está en el calendario y no en cada evento: **falta delegación** y no se aprovecha el polimorfismo. Un evento con lista de días obliga a modificar `estaLibre`.

**Señal:** cuando veas `esX()`, o un `if`/`or` que pregunta el tipo → "falta delegar y aprovechar el polimorfismo".

Solución:
```wollok
class Calendario {
  const eventos = []
  method estaLibre(fecha) = eventos.all({ evento => !evento.ocupaFecha(fecha) })
}
class EventoDiaCompleto {
  var property fecha
  method ocupaFecha(fechaDeseada) = fecha == fechaDeseada
}
class EventoVariosDias {
  const property fechas = []
  method ocupaFecha(fechaDeseada) = fechas.contains(fechaDeseada)   // ALGUNO de sus días
}
class Recordatorio {
  method ocupaFecha(fechaDeseada) = false                           // nunca ocupa
}
```
Errores típicos al resolverlo (leer cada método en castellano antes de escribirlo):
- `fechas.all({ fecha => fecha == fechaDeseada })` ❌: pide que **todos** sus días sean esa fecha. Un congreso del 10 al 12 "no ocuparía" el 11. Se quiere **alguno** → `contains` / `any`.
- `Recordatorio` devolviendo `true` ❌: diría que ocupa la fecha y bloquearía todas.
- Dejar `esRecordatorio()` ❌: es el mismo problema que se criticó (preguntar el tipo). Con `ocupaFecha` sobra, se borra.

```
┌─────────────────────┐  eventos *   ┌──────────────────────┐
│ Calendario          │─────────────▶│ ocupaFecha(fecha)    │ (interfaz común)
├─────────────────────┤              └──────────▲───────────┘
│ estaLibre(fecha)    │       ┌─────────────────┼──────────────────┐
└─────────────────────┘ ┌─────┴─────────────┐ ┌─┴────────────────┐ ┌┴─────────────────┐
                        │ EventoDiaCompleto │ │ EventoVariosDias │ │ Recordatorio     │
                        ├───────────────────┤ ├──────────────────┤ ├──────────────────┤
                        │ fecha             │ │ fechas           │ │                  │
                        ├───────────────────┤ ├──────────────────┤ ├──────────────────┤
                        │ ocupaFecha(fecha) │ │ ocupaFecha(fecha)│ │ ocupaFecha(fecha)│
                        └───────────────────┘ └──────────────────┘ └──────────────────┘
 Nota: los eventos son polimórficos para el Calendario porque todos entienden
 ocupaFecha(fecha). Un tipo nuevo de evento no obliga a tocar Calendario.
```
- La flecha es **asociación** (`eventos *`) porque `Calendario` los **guarda** en un atributo, no "usa".
- No aparece `esRecordatorio()` en ningún lado.

### Ejemplos mínimos de los conceptos más tomados

**Polimorfismo** (sin `if`, cada uno responde a su manera):

```wollok
object galvan    { method sueldo() = 15000 }
object baigorria { var empanadas = 0  method sueldo() = empanadas * 15 }

object gimenez {
  var dinero = 300000
  method pagarA(empleado) { dinero -= empleado.sueldo() }   // no sabe quién es
}
```

**Lo contrario del polimorfismo** (lo que se critica en los parciales):

```wollok
method sueldo(empleado) {
  if (empleado.tipo() == "fijo") return 15000
  else return empleado.empanadas() * 15        // un tipo nuevo obliga a modificar esto
}
```

**Herencia + `super`:**

```wollok
class Ave {
  var energia = 100
  method volar(km) { energia -= km }
}
class Petrel inherits Ave {
  var kmVolados = 0
  override method volar(km) {
    super(km)                    // hace lo de Ave
    kmVolados += km              // y además lo suyo
  }
}
```

**Composición** (el comportamiento que cambia es un objeto aparte):

```wollok
class Pesista {
  var property disciplina                                // se puede cambiar
  method horasDeEntreno() = disciplina.horas(self)
}
// pesista.disciplina(crossfit)  → mismo pesista, otra disciplina
```

**Delegación** (preguntarle al que sabe):

```wollok
// Mal: el post revisa la lista de otro
autor.amigos().contains(alguien)
// Bien: le pregunta a la persona
autor.esAmigoDe(alguien)
```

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
- **El estado lo modifica el propio objeto**: en vez de un setter para que otro haga la cuenta desde afuera (`cuenta.saldo(cuenta.saldo() - 100)`), una acción del propio objeto (`cuenta.extraer(100)`).
- **Estado vs. calculable**: si un dato se puede **calcular** a partir de otro (el nivel a partir de la experiencia), no se guarda: se calcula en un método. Guardarlo obliga a **mantener dos datos sincronizados**.
- **Números mágicos**: un valor suelto como `0.6` se nombra (`const porcentajeDisponible = 0.6`).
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

*Qué va entre los paréntesis de `super`:* `super` **no lleva nombre de método**: siempre llama al **mismo** método que estás redefiniendo, en la superclase. Entre paréntesis van **los argumentos que ese método necesita**: `volar(km)` → `super(km)`; `esDerrochon()` → `super()`.

| Pseudo-variable | ¿Dónde empieza el lookup? | ¿Cuándo se usa? |
|---|---|---|
| **`self`** | En la **clase del objeto receptor** (el lookup no cambia) | Para enviarle mensajes **al propio objeto** (la torcaza hace `self.volar(1)` y reutiliza lo de `Ave`) |
| **`super`** | En la **superclase de la clase donde está escrito** | Para reutilizar la versión de la superclase |

En ambos casos **el objeto receptor es el mismo**; solo cambia **desde dónde se busca**. *Clave de Template Method:* aunque el código esté en la superclase, `self.algo()` **busca primero en la subclase** del objeto real.

**Clases abstractas y concretas.** **Abstracta**: agrupa comportamiento de sus subclases y **no se instancia** (`Ave`). **Concreta**: tiene sentido instanciarla. En Wollok **no hace falta declararlo**: si nunca se hace `new Ave()`, es abstracta "naturalmente". Un **método abstracto** no tiene cuerpo: obliga a las subclases a implementarlo. No todas las superclases son abstractas.

**Qué se reutiliza con herencia — dos formas:** (1) **agregar** comportamiento usando lo heredado (la `Torcaza` hace `self.volar(1)` usando el `volar` de `Ave`); (2) **redefinir** lo heredado (`override` + `super`).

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

**Cuándo la herencia SÍ está bien** (las tres cosas a la vez):
1. **"Es un"**: el objeto es un caso particular del otro (un petrel **es un** ave), no lo "tiene".
2. **Es intrínseco, no temporal**: el objeto pertenece a esa clase **toda su vida**.
3. **Cambia poco comportamiento y el resto se comparte entero** (y con `super` se reutiliza lo que no cambia).

**Qué cuesta la composición** (para justificar por qué no siempre conviene): **más objetos**; hacen falta **mensajes públicos extra** para que la estrategia le pueda preguntar cosas al objeto; se pierde `super`. Se paga a cambio de poder **cambiar en tiempo de ejecución**: si el enunciado no lo pide, la herencia puede ser más simple.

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
*En una oración:* "en vez de resolverlo él, el objeto se lo pregunta a otro objeto que tiene guardado, y ese otro se puede cambiar".
*Ejemplos:* criterio de estudio del alumno, disciplina del pesista, **complejidad** de la tarea (reemplaza números mágicos e `if`s), tipo de publicación de un post, preferencia de un miembro de una comisión.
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
*En una oración:* "la superclase escribe la cuenta una vez y deja un hueco; cada subclase completa solo el hueco".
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
*En una oración:* "la hoja y la rama entienden los mismos mensajes, y la rama contiene componentes del tipo general, así que se pueden anidar".
*En el diagrama hay dos flechas* entre la rama y la superclase: la **herencia** (la rama **es un** componente, por eso se la usa igual que a una hoja) y la **asociación** `subtareas *` (la rama **tiene** componentes). Con las dos juntas se puede anidar.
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

### 4.14 Cómo aparece todo esto en el final y cómo responder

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

**Otros planteos que se repiten:**
- **Evaluadores / criterios / comisión** ("un conjunto de X que **todos** deben aprobar"): cada criterio es un objeto que entiende el mismo mensaje (`acepta(candidato)`) y el grupo los recorre con `all`. Si un criterio tiene varias condiciones, puede ser un objeto que contiene otros criterios (**Composite**). Para no repetir lógica entre criterios parecidos, **parametrizarlos** (`new MinimoDeHoras(minimo = 15)`).
- **"Qué cambios habría que hacer si se agrega X"**: contá cuántas clases hay que **tocar** vs. cuántas hay que **crear**. Nombrá: polimorfismo, delegación, composición, abierto/cerrado.
- **"Qué conceptos se aplicaron y qué beneficio aportan"**: el beneficio tiene que ser **concreto**: "se puede agregar X sin tocar Y", "se puede cambiar Z en tiempo de ejecución", "cada objeto tiene una responsabilidad", "no se repite lógica".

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

## 5. Lectura de código en Smalltalk

Algunos modelos de examen traen código **en Smalltalk**. Es lo mínimo para leerlo:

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

## 7. Cómo es el examen y cómo encararlo

> Sale de analizar los finales de 2026 y los modelos. El detalle de **qué se pregunta en cada paradigma y cómo responder** está en 2.12, 3.13 y 4.14.

### 7.1 Estructura fija
- Siempre hay **3 partes, una por paradigma** (el orden cambia: a veces Lógico → Funcional → Objetos, a veces Funcional → Lógico → Objetos). Como tenés que sacar 50% en cada una, **ninguna parte se puede regalar**.
- Las consignas casi nunca dicen "implementá X" a secas: piden **implementar + explicar qué concepto se usa y para qué**. Si escribís el código y no nombrás el concepto, perdés puntos.

### 7.2 Frecuencia de temas (para priorizar)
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

### 7.3 Plantilla para "V/F y justificar" (sirve en los tres paradigmas)
> **[Verdadero/Falso]**. *Porque* [concepto exacto]. *En el código*, [línea/objeto/predicado que lo muestra]. *Por lo tanto* [consecuencia: se puede/no se puede agregar X, no termina, no es inversible, etc.].

Si hay dos soluciones: repetí el esquema para **A** y para **B** (aunque la conclusión sea la misma). Es lo que dice "siempre hablar de ambas soluciones".

### 7.4 Errores que más cuestan puntos
- Responder **general**: "es mejor porque es más declarativo" sin decir *qué* del código lo hace.
- Escribir código sin decir **el concepto** cuando la consigna pide explicar.
- Dar una solución de Objetos **sin diagrama** cuando lo piden, o con diagrama que no coincide con el código.
- En Lógico: olvidar el **generador** y no mencionar **inversibilidad**.
- En Funcional: dar el tipo **sin justificar** o sin restricciones de typeclass.
- En V/F: responder solo "Verdadero" o "Falso".
