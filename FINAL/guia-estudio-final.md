# Guía de estudio — Final PDP (Funcional + Lógico + Objetos)

> Armada a partir de tus resúmenes de clase y los TPs. **No resuelve los modelos de examen**: te dice qué tipo de cosas toman y cómo contestarlas.
> Condición de aprobación (según los modelos): **≥60% total y ≥50% en cada paradigma**. O sea: no alcanza con ser fuerte en uno solo. Tratá de que los tres estén parejos.
> Después de repasar cada paradigma, mirá la **sección 8**: qué se repite en los 8 finales/modelos y cómo contestar cada tipo de consigna.
> Regla de oro de las respuestas: **puntual**. Una respuesta demasiado general es tan mala como una incompleta.

---

## 0. Cómo estudiar esto

1. **Primero la tabla transversal (sección 1)**: es lo que conecta los tres paradigmas y lo que más aparece en las preguntas teóricas ("¿qué es X y cómo se ve en cada paradigma?").
2. **Por paradigma, en este orden**: conceptos (qué es y para qué sirve) → ejemplo mínimo → "trampa típica" (V/F y errores comunes).
3. **Practicá escribiendo**, no leyendo. Para cada concepto, tapá la definición y escribila con tus palabras en 2 líneas. Si no podés en 2 líneas, no lo entendiste puntual.
4. **Código: a mano y sin ayuda.** El examen se resuelve en papel. Escribí a mano: una función con orden superior, un predicado con `forall`/`findall`/`not`, y una clase Wollok con su test.
5. **Pregunta teórica = definición + para qué sirve + ejemplo corto + (si piden) comparación**. Ejemplo corto = una línea de código o un caso concreto del enunciado.
6. **Para las preguntas de "justificá"**: afirmá, razoná con el concepto exacto (nombrándolo) y cerrá con la consecuencia. Tres frases alcanzan.
7. **Plan sugerido (ajustalo a tus días)**:
   - Día 1: sección 1 + Funcional completo + ejercicios a mano.
   - Día 2: Lógico completo + ejercicios a mano.
   - Día 3: Objetos completo (incluye diagrama de clases) + ejercicios a mano.
   - Día 4: repasar trampas V/F de los tres + hacer los dos modelos **vos**, cronometrada, y corregir con tus apuntes.
   - Último día: solo tablas y definiciones (secciones 1 y 5).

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

## 2. FUNCIONAL (Haskell)

### 2.1 Fundamentos
- **Transparencia referencial**: una expresión puede reemplazarse por su valor sin cambiar el comportamiento del programa. Se da porque las funciones son puras (misma entrada → misma salida, sin efecto).
- **Unicidad**: para cada entrada hay *una* salida (no hay "resultados distintos").
- **Variable** = incógnita matemática, no una caja que se modifica. No hay asignación destructiva.
- **Función**: se define por ecuaciones; se aplica por reducción.
- **Tipos**: `Int`, `Integer`, `Float`, `Bool`, `Char`, `String` (= `[Char]`), tuplas `(a, b)`, listas `[a]`. Las funciones también tienen tipo: `a -> b`.

### 2.2 Definición de funciones
**Guardas**: condiciones sobre la entrada, se evalúan en orden.
```haskell
signo n
  | n > 0  = 1
  | n < 0  = -1
  | otherwise = 0
```
- **Uso inadecuado de guardas**: cuando devolvés `True`/`False` a partir de una condición booleana (`f x | cond = True | otherwise = False` ⇒ es `f x = cond`), o cuando una guarda repite lo que ya hace el pattern matching.
- **Pattern matching**: descompone un valor según su forma (lista vacía / cabeza y cola, tupla, constructor).
```haskell
longitud []     = 0
longitud (_:xs) = 1 + longitud xs
```
- **`data`** y constructores (uno o varios):
```haskell
data Figura = Circulo Float | Rectangulo Float Float deriving (Show, Eq)
```
- **Record syntax**: nombrar los campos (`data Alumno = Alumno { nombre :: String, edad :: Int }`); da funciones de acceso gratis.
- **`deriving`**: pide que se generen instancias (`Show`, `Eq`, `Ord`, …) automáticamente.

### 2.3 Composición, aplicación parcial, currificación
- **Composición** `(f . g) x = f (g x)`: arma funciones nuevas sin nombrar el argumento. Se lee de derecha a izquierda.
- **Aplicación parcial**: pasar menos argumentos de los que espera la función devuelve una función. `(+ 1)`, `map (*2)`.
- **Currificación**: toda función de varios parámetros es en realidad una de un parámetro que devuelve otra función. Por eso `->` asocia a la **derecha**: `a -> b -> c` = `a -> (b -> c)`. `curry` / `uncurry` convierten entre la forma con tupla y la currificada.
- **Eta reduction (reducción-η)**: si el último parámetro aparece solo al final de ambos lados, se puede sacar. `f x = g (h x)` ⇒ `f = g . h`.
  - **No siempre se puede**: si el parámetro aparece más de una vez o no está al final (por ejemplo, entre otros parámetros o dentro de dos funciones) hay que reacomodar primero (con `flip`, `.`, etc.) o dejarlo explícito.
  - **Cuándo conviene**: cuando mejora la legibilidad. Si queda ilegible, no la apliques.
- **`$`**: aplicación con la menor precedencia; evita paréntesis. `f $ g $ h x`.
- **`flip`**: invierte el orden de los dos primeros argumentos.
- **Acoplamiento en funciones**: una función no debería asumir detalles de cómo está armado el dato más de lo necesario. Pasar funciones como parámetros desacopla.

### 2.4 Recursividad
- **Caso base** + **caso recursivo** que se acerca al base.
- **Estado como argumento**: como no hay variables mutables, lo que en imperativo sería una variable (acumulador) acá es un parámetro extra.
```haskell
sumaAcum acc []     = acc
sumaAcum acc (x:xs) = sumaAcum (acc + x) xs
```
- Muchas recursiones son un patrón repetido: ahí aparecen `map`, `filter`, `fold`.

### 2.5 Orden superior (el tema más tomado)
Una función es de **orden superior** si recibe funciones como parámetro o devuelve una función.

| Función | Qué hace | Ejemplo |
|---|---|---|
| `map f xs` | Transforma cada elemento | `map (*2) [1,2,3] = [2,4,6]` |
| `filter p xs` | Deja los que cumplen el predicado | `filter even [1..5] = [2,4]` |
| `all p xs` / `any p xs` | ¿todos / alguno cumplen? | `any even [1,3]` = False |
| `foldr f z xs` | Reduce de derecha a izquierda | `foldr (+) 0 [1,2,3] = 6` |
| `foldl f z xs` | Reduce de izquierda a derecha | |
| `takeWhile`, `dropWhile`, `zipWith`, `iterate` | variantes útiles | |

- **Patrón de abstracción**: si dos funciones hacen casi lo mismo y solo cambia una parte, esa parte pasa a ser un **parámetro función**. Ejemplo del TP: `aplicarEventosQue` abstrae "aplicar a un estado los eventos que cumplen cierta condición".
- **Cohesión**: cada función hace una sola cosa; las funciones chiquitas se combinan con composición y orden superior.
- **Declaratividad vs expresividad**:
  - *Declarativo*: describe **qué** (`filter even`).
  - *Expresivo*: se entiende qué hace por los nombres y la forma. Podés ser declarativo y poco expresivo (nombres feos, composición enroscada). Hay que buscar las dos.

### 2.6 Lambdas
- `\x -> x + 1`. Funciones anónimas.
- **Cuándo sí**: función chica, de un solo uso, que se pasa a otra función; no vale la pena nombrarla.
- **Cuándo no**: si tiene lógica no trivial, se repite o necesita nombre para explicar su intención → definirla con nombre. Tampoco si es equivalente a una aplicación parcial o composición más clara (`\x -> x * 2` ≈ `(*2)`).

### 2.7 Lazy evaluation y listas infinitas
- **Evaluación diferida (lazy)**: una expresión se evalúa solo cuando su valor se necesita (y como mucho una vez).
- Permite **listas infinitas** (`[1..]`, `repeat x`, `iterate f x`) mientras se consuma solo una parte (`take 5 [1..]`).
- **Trampas**:
  - `foldr (&&) False (repeat False)` **termina**: `&&` con primer argumento `False` corta (cortocircuito) y no mira el resto.
  - `foldl (&&) False (repeat False)` **no termina**: `foldl` recorre toda la lista antes de combinar.
  - `sum`, `length`, `last`, `reverse` sobre una lista infinita **divergen**. `any`/`takeWhile`/`take` sobre una infinita pueden terminar si se cumple una condición (`any even [1..]` termina; `all even [1..]` en cambio termina en el primer impar; `all (>0) [1..]` no termina).
  - Para decir si algo termina: ¿la función necesita ver **toda** la lista o puede cortar antes?

### 2.8 Sistema de tipos
- **Tipado estático y fuerte**, con **inferencia** (el compilador deduce tipos aunque no los escribas).
- **Polimorfismo paramétrico**: la función funciona igual para cualquier tipo (`length :: [a] -> Int`). Una variable de tipo en minúscula (`a`).
- **Polimorfismo ad-hoc** (sobrecarga): la función se comporta distinto según el tipo, mediante **typeclasses** (`Eq`, `Ord`, `Num`, `Show`). `(==) :: Eq a => a -> a -> Bool`: la parte `Eq a =>` es la restricción.
- **`instance`**: define cómo un tipo es miembro de una typeclass. `deriving` lo hace automáticamente.
- **Show para funciones**: no existe instancia de `Show` para funciones (no se puede imprimir una función), por eso `ghci> (+1)` da error.
- **Preguntas típicas**: "¿cuál es el tipo de esta expresión?" → resolver paso a paso: tipo de cada función, aplicar parcialmente, unificar variables de tipo. Si sobra una restricción de typeclass, anotarla (`Num a =>`).

### 2.9 Trampas V/F en Funcional
- "En Haskell se puede modificar una variable" → **Falso** (no hay asignación destructiva).
- "Una función con efecto puede usarse como argumento sin problema" → no existe efecto; es pura.
- "foldl y foldr dan siempre lo mismo" → **solo si** el operador es asociativo y las listas finitas. Con infinitas o con operador no asociativo cambian (y terminación).
- "Usar guardas siempre es declarativo" → no: guardas que devuelven `True`/`False` son un mal uso.
- "La composición solo sirve para funciones de un argumento" → la función de la izquierda recibe un único valor; con aplicación parcial se resuelve para más.

---

## 3. LÓGICO (Prolog)

### 3.1 Fundamentos
- **Programa** = base de conocimiento: **hechos** (`alumno(ana).`) y **reglas** (cláusulas de Horn: `cabeza :- cuerpo.`).
- **Consulta**: se le pregunta al motor. Puede ser:
  - **Individual** (todo cerrado): `alumno(ana).` → `true/false`.
  - **Existencial** (con variable): `alumno(X).` → "¿existe algún X?"; el motor da valores de X.
- **Universo cerrado**: lo que no está en la base (ni se deduce) se considera **falso** (Prolog asume que lo sabe todo). **Universo abierto**: lo que no se sabe es "desconocido". Prolog usa universo cerrado → es lo que justifica `not/1`.
- **Extensión vs comprensión**: un predicado se define por **extensión** si se listan todos sus casos (hechos), por **comprensión** si se define con una regla que describe cuándo se cumple.
- **AND** = coma `,` dentro de una regla. **OR** = varias cláusulas del mismo predicado (o `;`, pero se prefiere cláusulas separadas).
- **Unificación (`=`)**: no es asignación ni comparación aritmética; intenta hacer coincidir dos términos ligando variables. `X = 3` liga; `f(X, b) = f(a, Y)` liga X=a, Y=b.
- **`is/2`**: evalúa la expresión aritmética de la derecha y unifica con la izquierda. `X is 2 + 3` → X = 5; `X = 2 + 3` → X queda ligada a la **estructura** `2+3` (no a 5). La derecha de `is` debe estar **ligada** (si no, error).
- **Comparaciones aritméticas**: `<`, `>`, `=<`, `>=`, `=:=`, `=\=`; también requieren ambos lados ligados.

### 3.2 Inversibilidad y generadores
- Un predicado es **inversible** respecto de un argumento si se puede consultar con esa variable sin ligar y devuelve soluciones correctas.
- Para que un predicado que usa `not`, `is`, comparaciones o `forall` funcione, las variables deben estar **ligadas antes** → hace falta un **generador** (un predicado que liga la variable a los posibles valores, ej. `alumno(X)`).
- **Regla**: primero el generador, después las condiciones que consumen la variable.
```prolog
terminoAnio(Alumno, Anio) :-
    alumno(Alumno), anio(Anio),     % generadores
    forall(materiaDe(Anio, M), aprobo(Alumno, M)).
```
- Si falta el generador: `not(...)` o `forall(...)` con variable libre da resultados incorrectos o error. (Ejemplo clásico: `not(aprobo(A, M))` sin ligar A ni M: no dice "alguien que no aprobó", dice "no existe ningún caso").

### 3.3 No determinismo y backtracking
- Un predicado es **no determinístico** si puede tener varias soluciones; el motor las encuentra explorando alternativas y **volviendo atrás** (backtracking) cuando una falla.
- **Soluciones repetidas**: pasan cuando hay varias formas de llegar al mismo resultado (distintas cláusulas o varios generadores). Se corrige con `distinct/2` (o rediseñando para que no pase), no tapándolo con `findall + sort` sin pensar.
  - `distinct(X, pred(X))` devuelve cada valor de X una sola vez.
- **Orden de cláusulas y de condiciones**: afecta el **orden de las soluciones** y la **terminación** (recursión), no la verdad lógica.

### 3.4 Individuos, functores, listas
- **Individuo simple**: átomo (`ana`, `rojo`), número.
- **Individuo compuesto / functor**: estructura `nombre(arg1, arg2)`; sirve para **agrupar datos** (`curso(prog, 2025)`). **Un functor NO es un predicado**: no se consulta como hecho ni es verdadero/falso; es un dato.
- **Polimorfismo en Prolog**: un predicado trata distinto a los individuos según su forma, mediante pattern matching (unificación) sobre functores.
```prolog
puntos(gol(_), 3).
puntos(asistencia(_), 1).
```
- **Listas**: `[]`, `[H|T]`, `[a,b,c]`. Predicados útiles: `member/2`, `length/2`, `append/3`, `nth1/3`, `sumlist/2`, `max_member/2`, `msort`, `sort`, `last/2`.

### 3.5 Negación y cuantificación universal
- **`not/1`** (negación por falla): `not(P)` es verdadero si **no se puede probar** P. Solo es confiable con **variables ligadas** en P (por eso necesita generador antes).
- **`forall(Condicion, Accion)`**: "para todo caso que cumple Condicion, se cumple Accion".
  - **Verdad vacía**: si la Condicion nunca se cumple, `forall` es **verdadero** (no hay casos que violen). Ojo: "todos los alumnos de este curso aprobaron" es verdadero si el curso no tiene alumnos.
  - **"Pasarse de rosca"**: usar `forall` donde no hace falta o con condición que no restringe.
  - **Equivalencia**: `forall(C, A)` ≡ `not((C, not(A)))`. Es decir "no existe un caso que cumpla C y no cumpla A".
  - `forall` **no liga** variables: sirve solo para verificar, no para generar soluciones.
- **Máximo/mínimo sin listas (patrón de la cursada)**: "X es el más ... si no hay otro mayor".
```prolog
lenguajeMasDificil(L) :-
    tiempo(L, T),
    not((tiempo(_, OtroT), OtroT > T)).
```

### 3.6 `findall/3`
- `findall(Template, Goal, Lista)`: junta en una lista todos los valores de Template para los que Goal es verdadero. Siempre da lista (puede ser `[]`), nunca falla.
- **Variable libre en Goal** (que no está en Template y no está ligada antes): **mezcla** resultados de todos los casos en una sola lista.
```prolog
% MAL: junta los hijos de TODOS los padres
cantidadDeHijos(P, N) :- findall(H, hijo(H, _), L), length(L, N).
% BIEN: ligar el padre antes con un generador
cantidadDeHijos(P, N) :- padre(P), findall(H, hijo(H, P), L), length(L, N).
```
- Necesita **generador** previo para las variables que no van en el Template pero sí interesan.
- Típicos usos: contar (`length`), sumar (`sumlist`), máximo (`max_list`), promedio.

### 3.7 Recursividad
- **Caso base** (corta) + **caso recursivo** (se acerca al base).
- **Orden operacional**: el caso base va **primero** (o, en general, el orden importa para la terminación y para el orden de respuestas).
- **Dos mecanismos de terminación**: (1) el caso base se alcanza al reducir el problema (ej. lista que se achica hasta `[]`); (2) corte por un tope numérico o condición (ej. `N > 0`).
- Cuidado con la **recursión a izquierda** y con predicados que se llaman a sí mismos sin reducir el argumento → bucle infinito.
```prolog
ancestro(A, D) :- padre(A, D).
ancestro(A, D) :- padre(A, X), ancestro(X, D).
```

### 3.8 Diseño en Prolog
- **Functores vs predicados**: usá functores para **agrupar datos de un mismo individuo** y predicados para **relaciones**. No codifiques lógica en el nombre del predicado.
- **Listas vs predicados individuales**: si la cantidad de elementos es fija y cada uno tiene identidad/propiedad propia → predicados individuales (hechos). Listas cuando la cantidad varía y se opera sobre el conjunto.
- **Normalización**: cada dato en un solo lugar; no duplicar información que se puede deducir.
- **Acoplamiento adecuado**: un predicado no debería depender de cómo está *representado* otro dato; consultar a través de un predicado que abstraiga la representación.

### 3.9 Code smells (qué se corrige y cómo)
| Smell | Problema | Corrección |
|---|---|---|
| `findall + length` para saber si existe | Es un `exists` disfrazado | Consultar directamente el predicado |
| `findall + member` | Armar una lista para recorrerla | Consultar el predicado directo (el backtracking ya itera) |
| Doble negación `not(not(...))` | Ilegible | Reescribir sin doble `not` (o `forall` bien usado) |
| *Lazy predicate* (predicado que solo renombra a otro) | Capa inútil | Eliminarlo |
| *Hardcoding* (valores literales en reglas) | No generaliza ni se mantiene | Hechos/predicados que representen el dato |
| Repetir lógica en varias cláusulas | Duplicación | Predicado auxiliar |
| `forall` con condición vacía / mal usado | Verdad vacía | Revisar la condición |
| Resultado "true/false" armado a mano | Redundante | Dejar que la consulta falle o tenga éxito |

### 3.10 Testing con PlUnit
```prolog
:- begin_tests(parte).
test(es_alumno) :- alumno(ana).                      % tiene que dar true
test(no_es_alumno, fail) :- alumno(zoe).             % tiene que fallar
test(varios, nondet) :- alumno(_).                   % varias soluciones: aceptarlas
test(todos, set(A == [ana, juan])) :- alumno(A).     % el conjunto exacto de soluciones
:- end_tests(parte).
```
- `test(nombre)`: espera **una solución** (y que no deje choice points; si deja, avisa).
- `fail`: el test pasa si la consulta **falla**.
- `nondet`: admite múltiples soluciones.
- `set(X == Lista)`: compara el **conjunto** de respuestas (sin orden ni repetidos).
- **Clases de equivalencia**: probar un representante de cada tipo de caso (cumple / no cumple / borde / vacío).
- Para predicados **inversibles**: testear consulta individual y existencial.

### 3.11 Trampas V/F en Lógico
- "`X = 2 + 3` da 5" → Falso (es unificación con la estructura `2+3`; usar `is`).
- "Un functor es un predicado" → Falso.
- "`not(P)` y la negación lógica son lo mismo" → no: es **negación por falla** (universo cerrado).
- "`forall` con condición que no se cumple nunca da falso" → Falso (verdad vacía).
- "`findall` falla cuando no hay soluciones" → Falso (da `[]`).
- "El orden de las condiciones no importa" → no cambia el significado lógico pero sí puede cambiar terminación y funcionamiento con `not`/`is`.
- "Un predicado no inversible está mal" → no necesariamente; depende del uso. Pero si se pretende consultar con variable sin ligar, hay que agregar generador.

---

## 4. OBJETOS (Wollok)

### 4.1 Fundamentos
- **Objeto**: entidad con **identidad**, **estado** (atributos) y **comportamiento** (métodos). Un programa es objetos que **se envían mensajes**.
- **Mensaje** vs **método**: el *mensaje* es lo que se envía (`ana.saludar()`); el *método* es el código que se ejecuta como respuesta. Un mismo mensaje puede resolverse con métodos distintos según el receptor.
- **Interfaz** = conjunto de mensajes que un objeto entiende. **Implementación** = cómo lo hace. Quien envía solo conoce la interfaz.
- **Abstracción**: ver el objeto por lo que hace, no por cómo. **Encapsulamiento**: el estado interno no se toca desde afuera; solo se accede mediante mensajes.
- **Polimorfismo**: dos o más objetos entienden el mismo mensaje y quien lo envía los trata igual. Requiere **3 participantes**: el que envía el mensaje y al menos dos receptores polimórficos. Se da **en un contexto** (para ese mensaje), **no requiere herencia** ni que tengan toda la interfaz igual.
- **Method lookup**: al enviar un mensaje, se busca el método en el objeto (wko o su clase) y, si no está, en la superclase, y así hacia arriba. `self` = el receptor del mensaje (la búsqueda arranca en su clase real, aunque el método esté en una superclase). `super` = continuar la búsqueda desde la superclase del método actual.
- **Referencias**: `var` (se puede reasignar) vs `const` (no se reasigna la referencia, pero el objeto al que apunta sí puede mutar).
- **Identidad vs igualdad**:
  - `===` identidad: ¿es **el mismo** objeto?
  - `==` igualdad: ¿son **equivalentes**? Por defecto `==` es identidad; se redefine con `method ==(otro)` cuando tiene sentido (ej. value objects).
- **Inmutabilidad / value objects**: objetos sin estado modificable, comparables por valor. Los números, strings, fechas se comportan así.

### 4.2 Tipos de objetos
| | Qué es | Cuándo |
|---|---|---|
| **WKO** (well known object) | Objeto único, con nombre global | Una sola instancia, concepto singular |
| **Clase** | Molde para crear instancias (`new`) | Muchos objetos con el mismo comportamiento y distinto estado |
| **Instancia** | Objeto creado desde una clase | |
| **Objeto anónimo** | `object { ... }` en el lugar de uso | Tests (stubs) o comportamiento puntual sin nombre |

### 4.3 Sintaxis a recordar
```wollok
class Persona {
  var energia = 100            // atributo con valor inicial
  const property nombre        // genera getter (const: no setter)
  var property edad            // genera getter y setter

  method saludar() { return "hola " + nombre }   // con llaves y return
  method esMayor() = edad >= 18                  // con = : expresión única, sin return
  method comer() { energia += 10 }               // efecto: sin retorno
}
```
- `method m() = expr` equivale a `method m() { return expr }`. Se usa `{}` cuando hay más de una sentencia o efecto.
- `property` genera accesores; usalo solo cuando realmente se necesita exponer el atributo.
- **Sin llaves**, `if` ejecuta una sola sentencia: `if (cond) x.m()`.

### 4.4 Colecciones y bloques
- Bloque (closure): `{ x => x * 2 }`. Se pasa a mensajes de colección.
- Mensajes típicos: `filter`, `map`, `sum`, `max`/`min`, `any`, `all`, `count`, `find`, `forEach`, `size`, `isEmpty`, `add`, `remove`, `contains`.
- Solo `forEach` y los mensajes de modificación (`add`, `remove`) producen efecto. `filter`/`map`/`sum`… **no tienen efecto colateral**: devuelven una colección o valor nuevo.
- Distinguí `List` (con orden, admite repetidos) de `Set` (sin repetidos).

### 4.5 Manejo de errores
- **Excepciones**: `throw new Exception(message = "…")`; se atrapan con `try { … } catch e : TipoExcepcion { … } then always { … }`.
- **Alternativas peores**:
  - **Códigos de error** (devolver -1, null…): el que llama puede olvidar chequearlo; mezcla resultado y error.
  - **"Mirar al costado"** (no hacer nada y seguir): el error queda oculto, el sistema queda en estado inconsistente.
- **Pregunta vs acción**: una *pregunta* (`puedeX()`) devuelve un valor y no cambia estado; una *acción* (`hacerX()`) cambia estado. No mezclar (consistencia: una acción que falla debe **no dejar el estado a medias**: validar primero, modificar después).
- **Consistencia de retorno**: un método que a veces devuelve algo y a veces no, o distintos tipos, es una trampa.
- **Dónde se atrapa**: en el nivel que **puede hacer algo con el error** (informar, reintentar, compensar). Atrapar muy abajo y no hacer nada = mirar al costado.
- **Excepciones de usuario** (las lanzás vos por reglas de negocio) vs **de programa** (errores del código: `MessageNotUnderstood`, división por cero).

### 4.6 Testing en Wollok
```wollok
import ejemplo.*

describe "Personas" {
  const ana = new Persona(nombre = "Ana", edad = 20)

  test "ana es mayor" {
    assert.that(ana.esMayor())
  }
  test "no puede comer cuando está llena" {
    assert.throwsException({ ana.comer() })
  }
  test "gasta energía" {
    ana.correr()
    assert.equals(90, ana.energia())
  }
}
```
- **`assert`**: `that`, `notThat`, `equals`, `notEquals`, `throwsException`, `throwsExceptionWithMessage`.
- **Fixture**: lo común a varios tests, en el `describe` (se reinicia por test).
- **Stub / objeto anónimo de prueba**: reemplaza una colaboración (objeto que responde lo que el test necesita) para aislar lo que se prueba.
- **Clases de equivalencia**: un test por categoría de caso (válido, inválido, borde).
- **Qué testear**: comportamiento observable (mensajes y resultados), no la implementación interna.

### 4.7 Herencia vs composición
- **Herencia**: la subclase "es un" caso de la superclase; hereda atributos y métodos. Se fija **al crear** el objeto: **no cambia en el tiempo**.
- **Composición**: el objeto **tiene** otro objeto al que le delega; se puede cambiar la referencia en tiempo de ejecución.
- **Regla práctica**:
  - Si el criterio es **intrínseco y no cambia** durante la vida del objeto (un perro siempre es perro) → herencia.
  - Si **cambia en el tiempo** (un empleado pasa de junior a senior; una promoción vigente) → **composición** (Strategy/State: delegar en un objeto que se reemplaza).
- **Clases abstractas**: no se instancian; definen una base y dejan **métodos abstractos** que implementan las subclases. Si una subclase no cumple lo esperado, la clase base está mal pensada.
- **Cuidado**: heredar solo para reutilizar código (sin relación "es un") es una mala señal. Para reutilizar: componer y delegar.

### 4.8 Diseño: cohesión, acoplamiento, heurísticas
- **Cohesión**: una clase/método = una responsabilidad. Si hay `if` por "tipo", pensar polimorfismo.
- **Acoplamiento**: depender de mensajes (interfaz), no de la estructura interna de otros. Mínimo conocimiento: no encadenar `a.b().c().d()` ("Ley de Demeter").
- **Heurísticas**:
  - **Reificar**: convertir un concepto del dominio (una regla, un tipo, un criterio) en un objeto propio.
  - **Delegar**: el objeto que tiene los datos es quien debe resolver la tarea.
  - **Acotar el efecto**: que los métodos con efecto sean pocos, claros y estén en un solo lugar; preferir consultas sin efecto.
  - **Evitar `if` por tipo / flags**: usar polimorfismo.
  - **No repetir código**: método auxiliar, herencia (si corresponde), o composición.

### 4.9 Patrones del curso
**Strategy**: encapsular un algoritmo/criterio en un objeto intercambiable; el contexto delega en él. Es **composición** + polimorfismo.
```wollok
class Alumno {
  var criterioParaEstudiar          // la estrategia
  method estudiar(materia) { criterioParaEstudiar.cuantoEstudiar(materia, self) }
}
object intensivo { method cuantoEstudiar(m, a) = 8 }
object tranquilo { method cuantoEstudiar(m, a) = 2 }
```
- Uso: el comportamiento **varía/cambia en el tiempo** o hay varias formas de hacer lo mismo.

**Template Method**: la clase base define el **esqueleto del algoritmo** y delega pasos (métodos *primitivos*, abstractos) a las subclases.
```wollok
class Contenido {
  method esInteresante() = self.cumpleCriterioInteresante() && self.estaVigente()
  method cumpleCriterioInteresante()    // abstracto: lo define cada subclase
  method estaVigente() = true
}
```
- Uso: el **orden/estructura** del algoritmo es fijo y varían ciertos pasos. Se basa en **herencia**.

**Composite**: tratar igual un objeto simple y un compuesto (que contiene otros) mediante la **misma interfaz**; el compuesto delega en sus partes.
```wollok
class TareaSimple { var property horas  method duracion() = horas }
class TareaCompuesta {
  const subtareas = []
  method duracion() = subtareas.sum({ t => t.duracion() })
}
```
- ⚠ **Composite ≠ composición**: composición es "un objeto tiene a otro y le delega"; Composite es un patrón con estructura de árbol y polimorfismo entre simples y compuestos.

**Combinados** (aparecen en el TP): `Complejidad.costo(tarea)` como Template Method + Strategy: el esqueleto del cálculo está fijo y varía la estrategia de complejidad.

**Cómo elegir el patrón (para "justificá")**
| Situación | Patrón |
|---|---|
| Distintas formas intercambiables de hacer algo, o que cambian durante la vida del objeto | Strategy (composición) |
| Algoritmo con pasos fijos y variación en algunos pasos, según la subclase | Template Method (herencia) |
| Estructura recursiva: parte/todo tratados igual | Composite |

### 4.10 Diagrama de clases (UML) — receta
1. **Una caja por clase** (y por objeto/wko relevante), con nombre arriba, atributos y, si lo piden, métodos.
2. **Herencia**: línea con **triángulo vacío** apuntando a la **superclase**.
3. **Asociación** (A *tiene* B): línea entre cajas con **nombre del atributo** del lado de B y **multiplicidad** (`1`, `*`, `0..1`).
4. **"Usa"** (A recibe B por parámetro / lo usa sin guardarlo): línea **punteada** con flecha.
5. **Nota por patrón**: una anotación junto a las clases (`«Strategy»`, `«Template Method»`, `«Composite»`) indicando qué rol cumple cada una.
6. Verificá que cada **método abstracto** esté en la superclase y que las subclases lo implementen; que la **multiplicidad** coincida con el código (`const x = []` → `*`).
7. Cuando piden "diagrama para este código", leelo así: cada `class` → caja; `extends` → herencia; cada atributo que referencia otra clase → asociación; parámetros → "usa".

### 4.11 Trampas V/F en Objetos
- "El polimorfismo requiere herencia" → **Falso**.
- "Para que haya polimorfismo ambos objetos deben entender *todos* los mismos mensajes" → Falso: alcanza con el mensaje en juego.
- "`const` hace al objeto inmutable" → Falso: no se puede reasignar la referencia, el objeto sí puede cambiar.
- "`==` y `===` siempre dan lo mismo" → Falso.
- "Un método con `=` no puede tener efecto" → en la práctica es para expresiones (sin sentencias); si necesitás efecto, llaves.
- "Un wko se puede instanciar con `new`" → Falso.
- "Strategy se implementa con herencia" → es **composición** + polimorfismo (la herencia está en Template Method).
- "Es lo mismo composición que Composite" → Falso.
- "Una clase abstracta se instancia" → Falso.
- "Atrapar una excepción y no hacer nada es una buena práctica" → es "mirar al costado".
- "Con códigos de error es más seguro" → no: se pueden ignorar.
- "`filter` modifica la colección original" → Falso: devuelve otra.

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
| "Definir el tipo `Medicamento` / `Amuleto` / `Mejora` en base al modelo" | **Type synonyms**: `type Nombre = ...` | Mirar *cómo se usa* el tipo: si se aplica a una lista de síntomas y devuelve otra lista, es una función `[String] -> [String]`. Un `type` es solo un **alias**: no crea tipo nuevo ni agrega seguridad |
| "Funciones que son **transformaciones**" (planta → planta, caballero → caballero) | Funciones que reciben y devuelven datos del mismo tipo; **composición** para encadenar | Ver una mejora/amuleto/efecto como **función** `T -> T`; combinarlas con `.` o con `foldl`/`foldr` sobre una lista. Evitar repetir lógica: sacar a una función auxiliar la parte común y pasar lo que varía como parámetro |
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
   4. **Diagrama estático** (ver 4.10) con herencia/asociaciones/multiplicidades coherentes con el código.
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
