# Machete PDP — leer antes de entrar

> Lo mínimo para tener fresco. Si algo no se entiende, el desarrollo está en `guia-estudio-final.md` (la sección va entre paréntesis).

---

## 0. Cómo responder (vale para los 3 paradigmas)

- **Pregunta teórica** = definición + para qué sirve + ejemplo corto.
- **V/F**: **[V/F]**. *Porque* [concepto exacto]. *En el código*, [línea concreta]. *Por lo tanto* [consecuencia].
- **Dos soluciones**: hablar de **las dos** (A y B), aunque la conclusión sea la misma.
- **Declarativo ≠ expresivo**: declarativo = menos *cómo* (sin recorrido, acumulador ni contadores); expresivo = se entiende al leerlo (nombres, estructura). Responder **por separado**.
- **Nunca**: código sin nombrar el concepto, "es mejor" sin señalar la línea, V/F sin justificar.
- Hay que aprobar **cada** paradigma: no regalar ninguna parte.

---

## 1. FUNCIONAL (Haskell)

**Bases**
- **Transparencia referencial**: una expresión siempre vale lo mismo; se puede reemplazar por su valor.
- **Sin efecto**: no se modifica nada, se devuelve un dato **nuevo** (`planta { hidratacion = 70 }` es una copia).
- **Orden superior**: función que recibe o devuelve funciones (`filter esFuerte`, `modificarVida (+ 2)`).
- **Currificación**: toda función recibe **un parámetro a la vez** (`a -> b -> c` = `a -> (b -> c)`). Por eso existe la **aplicación parcial**: pasar menos parámetros devuelve una función que espera el resto (`filter even`, `(> 15)`).
- **Composición** `f . g`: aplica **primero `g`**; la salida de `g` entra en `f`. Se lee de derecha a izquierda.
- **Regla de lectura**: la aplicación va antes que cualquier operador. `f h . g 3` = `(f h) . (g 3)`. Para aplicarle una composición a un valor: `(f . g) x`.
- **Sección compuesta va entre paréntesis propios**: `((== x) . marca)` ✅ · `(== x . marca)` ❌ (el `.` agrupa primero).
- **Parámetro oculto**: si la definición termina en composición, falta un parámetro (lo que entra a la función de más a la derecha).
- **Eta reducción**: se saca el parámetro solo si aparece **una vez y al final** de los dos lados. ❌ si aparece dos veces, está en el medio o hay pattern matching sobre él.

**Herramientas**

| | Qué hace | Tipo |
|---|---|---|
| `map` | Transforma cada elemento (independientes) | `(a -> b) -> [a] -> [b]` |
| `filter` | Se queda con los que cumplen | `(a -> Bool) -> [a] -> [a]` |
| `all` / `any` | ¿Todos? / ¿Alguno? | `(a -> Bool) -> [a] -> Bool` |
| `foldl` | Reduce con acumulador **a la izquierda** | `(b -> a -> b) -> b -> [a] -> b` |
| `foldr` | Reduce con acumulador **a la derecha** | `(a -> b -> b) -> b -> [a] -> b` |
| `$` | Aplica función a valor (ahorra paréntesis) | `(a -> b) -> a -> b` |
| `flip` | Invierte los dos primeros parámetros | `(a -> b -> c) -> b -> a -> c` |

- **Aplicar una lista de transformaciones en cadena**: `foldl (\acum f -> f acum) inicial funciones` (= `foldl (flip ($))`). El valor inicial es la **semilla**.
- **Aplicar todas a un mismo valor por separado**: `map ($ valor) funciones`.
- `:` agrega **un elemento adelante**; `++` junta **dos listas** (`xs ++ [x]` agrega al final).
- `(- 1)` es el número −1, no una sección → `subtract 1`.
- **Pattern matching**: definir una función por casos según la **forma** del dato, y en el mismo paso **ponerle nombre a sus partes** (`largo [] = 0` / `largo (x:xs) = 1 + largo xs`). Se prueba de arriba hacia abajo: el caso más específico va primero.
- **Pattern matching vs guardas**: el pattern matching pregunta **qué forma tiene** el dato; las guardas, **si se cumple una condición**.
- **Guardas** que devuelven `True`/`False` = mal uso: devolvé directamente la condición.

**Lazy evaluation** (2.10) — evalúa **solo lo necesario, cuando se necesita**.
- Con lista infinita **termina** si el resultado depende de una parte finita: `head`, `take n`, `any` que encuentra, `all` que encuentra un `False`, pedir un campo que no es la lista (`nombre caballero`).
- **No termina**: `sum`, `length`, `foldl`, `elem` de algo que no está, `all` que siempre da `True`, **mostrar la lista entera** en consola.
- Si preguntan "¿cuándo termina y cuándo no?": dar **los dos escenarios para cada función**. Truco: "¿qué necesita **encontrar** para cortar?" (`take 3 . filter p` termina si hay ≥ 3 que cumplen; si hay menos, no).
- Puede dar `False` pero nunca `True` (ej.: "¿es creciente?" corta al encontrar un par que no sube).
- Lista infinita de transformaciones: **todas en cadena** (fold) → no se conoce el resultado; **cada una por separado** (map) → sí (se puede pedir `take n`).

**Tipos** (2.11) — método para inferir:
1. Escribí el esqueleto: un hueco por parámetro + resultado.
2. Para cada parámetro preguntá: ¿se aplica a algo? (→ función) ¿se le pasa a `map`/`filter`/...? (→ copiá ese tipo) ¿se compara/suma? (→ `Ord`/`Num`).
3. Juntá y poné las restricciones antes del `=>`.
- Typeclasses: `Num` (+, −), `Ord` (>, <), `Eq` (==), `Integral` (`even`, `div`), `Show` (mostrar).
- **Las funciones no son `Show`, `Eq` ni `Ord`**: mostrar una función en consola da error.
- `type` = **alias** (`type Mejora = Planta -> Planta`); `data` = **tipo nuevo**, y cada campo del record genera una función (`hidratacion :: Planta -> Number`).
- **Polimorfismo paramétrico** (`a`, sin restricción: `length`) vs **ad-hoc** (typeclass, cambia según el tipo: `+`).

**Trampas V/F**: `f . g` aplica primero `g` · `foldl` y `foldr` no siempre dan lo mismo (`/`, listas infinitas: solo `foldr` puede terminar) · `type` no crea tipo nuevo · `any` con infinita termina solo si alguno cumple · no hay asignación.

---

## 2. LÓGICO (Prolog)

**Bases**
- **Hecho** = algo que es verdad; **regla** = verdad que se deduce. **Universo cerrado**: lo que no está en la base (ni se deduce) es falso → no se escriben hechos negativos.
- **Coma = AND**; el **OR son dos cláusulas**.
- **Relación simétrica**: dos cláusulas, una por cada orden (`aliados(A,B) :- tratado(A,B).` y `aliados(A,B) :- tratado(B,A).`). **Nunca** `aliados(A,B) :- aliados(B,A).` (loop).
- `=` **unifica** (no calcula): `X = 2+3` da la estructura `2+3`. Para calcular: `X is 2+3`.
- Lo que se **deduce** no se escribe como hecho (si cambia el dato base, la base se contradice).

**Inversibilidad** (el concepto más preguntado, 3.6)
- Un predicado es **inversible** si se puede consultar con variables **libres** (no solo ligadas).
- **No inversibles**: `is` (lado derecho), comparaciones (`>`, `<`, `\=`), `not`, `forall`, `findall` (sus variables de afuera). Necesitan las variables **ya ligadas**.
- **Solución**: un **generador antes** (`persona(P)`), que liga la variable con cada individuo.
- **Elegir bien el generador**: que proponga **cada individuo una vez** (`persona(P)`), no pares (`programa(P, _)` repite a quien programa varios y pierde a quien no programa nada).

**`not/1`**
- Negación **por falla**: "no se puede probar".
- **No liga**: si encuentra algo, falla; si no encuentra, no hay valor que devolver. Por eso: **generador antes** y `not` como **filtro al final**.
- Con la variable **ligada** pregunta "¿**este** no...?" (persona por persona). Con la variable **libre** pregunta "¿**nadie**...?" → si existe uno solo que cumple, da `false`.

**`forall/2`** — `forall(Antecedente, Consecuente)` = "para todo lo que cumple A, se cumple C".
- **Cuál es cuál**: condición = **qué recorrés** ("todos los ___", suele ser un hecho de la base); consecuencia = **qué le exigís a cada uno**. Truco: *"**Para cada** [condición], **tiene que** [consecuencia]"* → "todos los lenguajes que programa son difíciles" = `forall(programa(P, L), esDificil(L))`.
- **Lo fijo** ("una misma persona") se **liga antes** con un generador. Lo que aparece libre por primera vez adentro **cambia en cada vuelta**.
- **Lo que se recorre** ("todos los posts") va libre en el antecedente.
- **Verdad vacía**: si el antecedente no tiene casos → **verdadero**. Se arregla con un generador que exija que exista (`post(Usuario, _)`).
- `forall(A, B) ≡ not((A, not(B)))`.
- "Al menos uno **de cada uno**" → `forall` con el generador en el consecuente.
- `forall` se satisface **a lo sumo una vez**; lo existencial, **una vez por cada forma de demostrarlo** → repetidos.

| Enunciado | Herramienta |
|---|---|
| "existe alguno" | objetivo común: `programa(P, L), esDificil(L)` |
| "ninguno" | `not((programa(P, L), esDificil(L)))` |
| "todos" | `forall(programa(P, L), esDificil(L))` |

**`findall/3`** — `findall(Plantilla, Consulta, Lista)`.
- Sin soluciones da `[]` (no falla).
- Con variable libre que debería estar fija → **mezcla** resultados de todos (ligar antes con generador).
- `findall` + `length` innecesario = menos declarativo.

**`distinct/2`** — `distinct(Testigo, Consulta)`: el testigo es **lo que no se tiene que repetir** (lo que devuelve el predicado).

**Functores** = individuos compuestos (datos, no predicados): `vino(malbec, 2020)`.
- **Polimorfismo**: un solo predicado (`toma/2`) para todos los tipos, y el **pattern matching** distingue cuando hace falta (`toma(P, vino(malbec, _))`).
- Mantienen junta la identidad (patada **a la cabeza** ≠ patada **a la pierna**).

**Trampas V/F**: `forall` sin casos da **verdadero** · `findall` sin soluciones da `[]` · `findall` con libre mezcla (no da error) · el orden **sí** importa para `not`/`is`/comparaciones · no inversible no siempre es error (`is` no puede serlo) · un functor no es un predicado.

---

## 3. OBJETOS (Wollok)

**Bases**
- **Mensaje** = el *qué* (`pepita.volar(10)`); **método** = el *cómo*. **Interfaz** = mensajes que entiende.
- **Encapsulamiento**: el objeto resuelve lo suyo; **el estado lo modifica el propio objeto** (`cuenta.extraer(100)`, no un setter desde afuera).
- **Delegación**: pedirle a otro lo que **él** sabe (`grupo.puedeVerlo(alguien)`, no `grupo.miembros().contains(alguien)`).
- **Polimorfismo**: objetos distintos entienden **el mismo mensaje** y quien lo manda **no sabe cuál es**. **No requiere herencia**; basta con entender **al menos ese** mensaje.
- **Abierto/cerrado**: agregar un caso = **crear** una clase/objeto, no **modificar** lo existente (sin `if` por tipo).
- **Estado vs. calculable**: lo que se puede calcular no se guarda. **Números mágicos** → `const` con nombre.
- `===` identidad (fija) · `==` igualdad (redefinible). `const` no hace inmutable al objeto, solo la referencia.

**Sintaxis**
- `method x() = expresión` → devuelve un valor, **sin efecto**. `method x() { ... }` → para efecto (o con `return`).
- `var` (reasignable) · `const` (no) · `var property x` genera getter y setter.
- wko: `object pepita { }` (único, sin `new`) · clase: `new Libro(precio = 500)`.
- Bloques: `lista.filter({ x => x.esFuerte() })`; `filter`/`map` devuelven **otra** colección. `flatMap` = `map` que devuelve listas + aplanar.
- `self` = el receptor; se puede pasar como argumento (`tipo.puedeVer(self, alguien)`).

**Herencia**
- **"Es un"** + **intrínseco** (no cambia en la vida del objeto) + cambia poco comportamiento → herencia.
- `override` redefine; `super(args)` ejecuta el método **de la superclase con los mismos argumentos** (`volar(km)` → `super(km)`). Usar `self.volar()` adentro del override = loop infinito.
- **Clase abstracta**: no se instancia. Valor distinto → **instancia**; comportamiento distinto → **subclase**.
- **Un objeto no cambia de clase** → si puede cambiar, **composición**.

**Herencia vs composición** (la más tomada)

| | Herencia | Composición |
|---|---|---|
| Relación | "es un" | "tiene un" + delega |
| ¿Cambia en runtime? | No | **Sí** |
| Combinar criterios | Explosión de subclases | Combinar objetos |
| Costo | — | Más objetos, mensajes públicos extra, se pierde `super` |

**Patrones**
- **Strategy**: "el objeto delega en otro que tiene guardado y se puede cambiar". **Composición + polimorfismo** (no herencia). Señales: "puede cambiar", "cada uno decide distinto", "se agregan criterios".
- **Template Method**: "la superclase escribe la cuenta una vez y deja un hueco; cada subclase completa el hueco". **Herencia**. Señal: "todos hacen X y además algo propio".
- **Composite**: "la hoja y la rama entienden los mismos mensajes, y la rama contiene del tipo general". Dos flechas: herencia (**es un**) + asociación `*` (**tiene**). **Composite ≠ composición**.

**Diagrama estático (convenciones de la cátedra)**
- Caja en 3 partes: **nombre / atributos / métodos**. wko también va como caja.
- Herencia: **flecha con triángulo** hacia la superclase.
- Asociación (atributo que referencia a otro): **línea llena** con nombre del atributo y `1` o `*`.
- "Usa" (lo recibe por parámetro, lo crea o nombra un wko, **sin guardarlo**): **línea punteada**. Pregunta clave: **¿lo guarda en un atributo?** Sí → asociación.
- Las flechas unen **objetos/clases, nunca métodos** (que un método llame a otro no se dibuja).
- Polimorfismo sin herencia: caja de **interfaz común** con el mensaje compartido. Nota con el nombre del patrón.
- **Tiene que coincidir con el código.**

**Errores**: excepciones (`throw`), no códigos de error. Validar **antes** de producir efectos (si falla, no debe quedar estado a medias). No atrapar y no hacer nada.

**Planteos típicos**
- "Un conjunto de criterios que **todos** deben aprobar" → cada criterio entiende `acepta(x)`, el grupo usa `all`. Parametrizarlos para no repetir (`new MinimoDeHoras(minimo = 15)`).
- **`esX()` o `if`/`or` preguntando el tipo** → falta delegación: cada objeto responde el mensaje (`evento.ocupaFecha(f)`), y el que pregunta no sabe cuál es. Leer cada método en castellano: ¿"alguno" (`any`/`contains`) o "todos" (`all`)?
- "Qué cambios si se agrega X" → contar cuántas clases se **tocan** vs. se **crean**; nombrar polimorfismo, delegación, composición, abierto/cerrado.
- "Qué beneficio aporta" → concreto: "se agrega X sin tocar Y", "se cambia Z en runtime", "no se repite lógica".

**Trampas V/F**: polimorfismo **no** requiere herencia · Strategy **no** es herencia · Composite ≠ composición · `const` no hace inmutable al objeto · `filter` no modifica la original · con herencia no se cambia de tipo en runtime · más herencia ≠ más reutilización · un wko no se instancia.

---

## 4. Comparar paradigmas (una frase por cada uno)

| | Funcional | Lógico | Objetos |
|---|---|---|---|
| Unidad | Función | Predicado | Objeto + mensajes |
| Ejecutar | Evaluar expresión | Consulta (unificación + backtracking) | Enviar mensaje |
| Estado | No hay; viaja como argumento | No hay asignación; variable ligada no cambia | Atributos + efecto, controlado con encapsulamiento |
| Polimorfismo | Paramétrico / typeclasses | Functores + pattern matching | Mismo mensaje, objetos distintos |
| Errores | Tipos (los detecta el compilador) | Falla = "no" (universo cerrado) | Excepciones |
