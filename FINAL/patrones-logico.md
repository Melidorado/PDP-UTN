# Patrones de Lógico (Prolog) — para reconocer y escribir rápido

> Cada patrón tiene: **cómo lo reconocés en el enunciado**, **la plantilla**, **un ejemplo de los que resolvimos** y **la trampa típica**. Todos los ejemplos están probados en SWI-Prolog.

---

## 0. Antes de cualquier patrón: el método

1. **Inventá 3 o 4 hechos** de ejemplo en el borrador.
2. **Resolvelo a mano**, en castellano y paso a paso.
3. **Cada verbo es una herramienta**:

| Lo que hacés a mano | Herramienta |
|---|---|
| "busco **alguno**" | consulta común |
| "busco **todos** y los **anoto**" | `findall` |
| "**cuento**" | `length` |
| "**sumo**" | `sumlist` |
| "hago una cuenta" | `is` |
| "**ninguno** / no hay" | `not` |
| "**todos** cumplen" | `forall` |

4. **Revisá los casos borde**: ¿y si no hay ninguno? (lista vacía, `forall` sin casos) ¿Sale algo repetido?

**Reglas que valen para todos los patrones:**
- La **coma es Y**. El **O son dos cláusulas**.
- **Adentro de los argumentos va un dato, nunca una llamada**: `show(B, _, duracion(F))` está mal → `show(B, _, F), duracion(F, Minutos)`.
- Lo **no inversible** (`not`, `forall`, `findall`, `is`, `>`, `\=`) necesita las variables **ya ligadas** → **generador antes**.
- Mayúscula = variable. Los nombres de predicados van en minúscula.

---

## 1. Relación simétrica

**Lo reconocés:** "en cualquier orden", "bilateral", "si A con B, entonces B con A". La base guarda un solo orden.

```prolog
relacion(A, B) :- hecho(A, B).
relacion(A, B) :- hecho(B, A).
```

**Ejemplo (clanes):**
```prolog
estanAliados(ClanA, ClanB) :- tratadoDirecto(ClanA, ClanB).
estanAliados(ClanA, ClanB) :- tratadoDirecto(ClanB, ClanA).
```
Es completamente inversible porque cada cláusula se resuelve con un hecho, y los hechos ligan las dos variables.

**Trampa:** `estanAliados(A, B) :- estanAliados(B, A).` → **loop infinito**.

---

## 2. Generador + condición (inversibilidad)

**Lo reconocés:** siempre que haya `not`, `forall`, `findall`, `is` o comparaciones, o cuando pidan "que sea inversible".

```prolog
predicado(X) :-
    generador(X),          % liga X: le dice a Prolog entre quiénes buscar
    condicionNoInversible(X).
```

**Ejemplo (programadores):**
```prolog
outsider(Persona) :-
    programa(Persona, _),                      % generador
    not(programa(Persona, javascript)).        % Persona llega ligada
```
- **Con generador**, al `not` le llega `not(programa(juan, javascript))`: "¿**juan** no programa JS?". Va persona por persona → juan, luz.
- **Sin generador**, le llega `not(programa(Persona, javascript))`: "¿**nadie** programa JS?". Encuentra a ana → `false`.

**Trampa:** el generador tiene que ir **antes**, no después.

---

## 3. Generador de individuos (sin repetir)

**Lo reconocés:** necesitás recorrer personas, bandas o clanes, pero solo tenés hechos que los **relacionan** con otra cosa.

```prolog
individuo(X) :- distinct(X, relacion(X, _)).
```

**Ejemplo (bebidas):**
```prolog
persona(Persona) :- distinct(Persona, toma(Persona, _)).
```
- `toma(Persona, _)` solo es un **generador de pares**: gisela toma 2 bebidas → sale **2 veces**.
- Si existe un hecho de individuos (`banda(B, _)`, `clan(C, _, _)`, `maduracionPosible(M)`), **usá ese**: da cada uno una vez e incluye a los que no tienen relaciones.

---

## 4. "Existe alguno" → consulta común

**Lo reconocés:** "tiene **algún**", "existe", "al menos uno".

```prolog
predicado(X) :- relacion(X, _).
```

**Ejemplo (tragos):**
```prolog
algunPrepara(Trago) :- prepara(_, Trago).
```

**Trampa:** puede devolver **repetidos** (una vez por cada forma de demostrarlo). Si importa → `distinct`.

**Smell:** `findall` + `length` + `> 0` para esto. Si contás solo para ver si es mayor que 0, no cuentes: preguntá directo.

---

## 5. "Ninguno" → generador + `not`

**Lo reconocés:** "**ninguno**", "no tiene", "no hay", "nunca".

```prolog
predicado(X) :-
    generador(X),
    not(condicion(X)).
```

**Ejemplo (barricas):** el estado es válido pero no tiene ninguna barrica.
```prolog
estadoVacio(Maduracion) :-
    maduracionPosible(Maduracion),
    not(barrica(_, _, Maduracion)).
```

**Para negar varias cosas juntas**, doble paréntesis: `not((programa(P, L), esDificil(L)))`.

**Smell:** `cantidadDeBarricas(M, 0)` (contar para ver si es 0) funciona, pero es menos declarativo.

---

## 6. "Todos" → generador + `forall`

**Lo reconocés:** "**todos**", "cualquier", "para cada", "siempre".

**Para saber qué va en cada lado:** *"**Para cada** [lo que se recorre], **tiene que** [lo que se exige]"*.

```prolog
predicado(X) :-
    generador(X),                                      % lo FIJO se liga antes
    forall(loQueSeRecorre(X, Y), loQueSeExige(Y)).
```

**Ejemplo (bebidas):** "todo lo que toma tiene alcohol".
```prolog
tieneProblemas(Persona) :-
    persona(Persona),
    forall(toma(Persona, Bebida), tieneAlcohol(Bebida)).
```

**Ejemplo (clanes):** "ninguno de sus aliados comparte el recurso" = "para cada aliado, tiene que tener recurso distinto".
```prolog
cumpleDiversidadComercial(Clan) :-
    clan(Clan, _, _),
    forall(estanAliados(Clan, OtroClan), tieneRecursoDistinto(Clan, OtroClan)).
```

**Trampas:**
- **Invertir los lados.** "Para cada clan con recurso distinto, tiene que estar aliado" dice otra cosa: que está aliado con **todos** los de recurso distinto.
- **Verdad vacía:** si no hay casos, el `forall` da **verdadero**. Ver patrón 7.

---

## 7. "Tiene X y todos sus X cumplen" (evitar la verdad vacía)

**Lo reconocés:** "todos sus shows…", "el estado **tiene barricas** y todas…", y alguien sin X **no** debería cumplir.

**Opción A: generador que sale de X, con `distinct`.**
```prolog
bandaEstrella(Banda) :-
    distinct(Banda, show(Banda, _, _)),                          % solo bandas con shows, una vez cada una
    forall(show(Banda, Escenario, _), Escenario == principal).
```

**Opción B: generador normal + "no está vacío".**
```prolog
todasIntensas(Maduracion) :-
    maduracionPosible(Maduracion),
    not(estadoVacio(Maduracion)),                                % tiene barricas
    forall(barrica(_, Intensidad, Maduracion), Intensidad > 70).
```

| Versión | Resultado | Problema |
|---|---|---|
| Solo `forall` | aparece **nuevaOla** (sin shows) | Verdad vacía |
| `banda(B, _), show(B, _, _), forall(...)` | **losPiojos, losPiojos**, soda | Repetidos |
| Opción A o B | losPiojos, soda | ✅ |

**Pregunta de control:** cada vez que escribas un `forall` → *"¿y si no hay ningún caso?"*

---

## 8. "Una misma X para todos" (qué va ligado antes del `forall`)

**Lo reconocés:** "**una misma** persona", "**el mismo** fan", "alguien que… todos".

Traducilo a *"Existe **[lo fijo]** tal que, para todo **[lo que se recorre]**, se cumple **[lo que se exige]**"*. **Lo fijo se liga antes** del `forall`. Si aparece por primera vez adentro, **cambia en cada vuelta**.

**Ejemplo (posts):** un usuario tiene fans si **una misma persona** le dio me gusta a **todos** sus posts.
```prolog
tieneFans(Usuario) :-
    distinct(Usuario, (
        post(Usuario, _),                                   % liga Usuario (y exige que tenga posts)
        meGusta(Fan, _),                                    % liga Fan: el MISMO en todas las vueltas
        forall(post(Usuario, Post), meGusta(Fan, Post))     % recorre Post
    )).
```
Sin `distinct`, ana sale una vez por cada post y por cada fan que cumpla.

---

## 8b. Ligada vs libre adentro de `forall` / `not` (ejemplo: obsesivos)

**La idea clave:** antes de leer un `forall` o un `not`, mirá qué variables **ya traen valor**.

| La variable… | Adentro del `forall` / `not` significa… |
|---|---|
| **ya venía ligada** (tiene valor antes de entrar) | **"ESA"**: un valor fijo, el mismo en todas las vueltas |
| **está libre** (aparece por primera vez) | **"ALGUNA"**: en cada vuelta puede valer cualquier cosa |

Además, el `forall` y el `not` **nunca ligan** variables: no te "devuelven" a nadie. Por eso lo que querés como respuesta tiene que estar ligado antes.

**Enunciado:** un cliente es obsesivo si **solo compra productos de una marca**. Solo aye es obsesiva; martina compra de laSerenisima y de nereida.
```prolog
marca(cindor, laSerenisima).      compro(martina, latuna).
marca(latuna, nereida).           compro(martina, cindor).
marca(serenito, laSerenisima).    compro(aye, cindor).
cliente(Cliente) :- compro(Cliente, _).   compro(aye, serenito).
```

Lo que hay que decir es: "**ESE** cliente, **todos** sus productos son de **ESA** marca". Entonces:
- `Cliente` → **ligado** antes ("ese")
- `Marca` → **ligada** antes ("esa")
- `Producto` → **libre** (es lo que se recorre)

### Las tres versiones mal (y qué dice cada una en castellano)

**a) `Marca` libre**
```prolog
obsesivo(Cliente) :- cliente(Cliente),
    forall(compro(Cliente, Producto), marca(Producto, Marca)).
```
- **Se lee:** "Para cada producto que compró ESE cliente, tiene que tener **ALGUNA** marca".
- **A mano con martina:**
  - latuna: ¿tiene alguna marca? Sí (nereida).
  - cindor: ¿tiene alguna marca? Sí (laSerenisima).
  - Da **true** ❌. Como `Marca` está libre, en cada vuelta puede ser otra; nunca exige que sea la misma.
- **Resultado:** todos son obsesivos, y repetidos (`cliente/1` da martina 2 veces).

**b) `Cliente` libre (no hay generador)**
```prolog
obsesivo(Cliente) :- marca(_, Marca),
    forall(compro(Cliente, Producto), marca(Producto, Marca)).
```
- **Con `obsesivo(aye)`:** `Cliente` viene ligado desde la consulta.
  - Con Marca = laSerenisima: cindor y serenito son de laSerenisima. true ✅
  - Pero da aye **2 veces**, porque laSerenisima aparece 2 veces en `marca`.
- **Con `obsesivo(X)`:** `Cliente` está libre, entonces significa "ALGUNO".
  - Se lee: "Para cada compra **de cualquier cliente**, tiene que ser de esa marca".
  - Mezcla las compras de todos (latuna es de nereida, cindor de laSerenisima). Ninguna marca cumple.
  - Da **false** ❌: "no hay obsesivos".
- **Problema:** no es inversible.

**c) `Producto` ligado y `Marca` libre**
```prolog
obsesivo(Cliente) :- marca(Producto, _),
    forall(compro(Cliente, Producto), marca(Producto, Marca)).
```
- **Con Producto = cindor, se lee:** "Para cada vez que ese cliente compró **cindor**, cindor tiene que tener **ALGUNA** marca".
  - Ya no recorre los productos del cliente: mira **uno solo**.
  - Y "tiene alguna marca" nunca falla.
- **Resultado:**
  - `obsesivo(martina)` da true ❌ (3 veces).
  - `obsesivo(pepe)`, que ni existe, da **true** ❌ (verdad vacía: pepe no compró cindor).
  - `obsesivo(X)` da true **sin decir quién es X**.

| | Cliente | Marca | Producto | ¿Qué sale mal? |
|---|---|---|---|---|
| **Correcto** | ligado | ligada | libre (se recorre) | — |
| a | ligado | **libre** | libre | todos son obsesivos |
| b | **libre** | ligada | libre | no inversible: mezcla las compras de todos |
| c | **libre** | **libre** | **ligado** | todo da true, hasta pepe |

**Cómo justificarlo en el examen:** decí **qué variable** está mal ligada y **qué consecuencia** tiene. Por ejemplo: "como `Marca` no llega ligada al `forall`, en cada vuelta puede tomar un valor distinto, entonces no exige que sea una misma marca y da verdadero para martina".

### La solución correcta

**Con `forall`:**
```prolog
obsesivo(Cliente) :-
    distinct(Cliente, (cliente(Cliente), marca(_, Marca),
        forall(compro(Cliente, Producto), marca(Producto, Marca)))).
```

**Con `not`** (si la consigna lo pide):
```prolog
obsesivo(Cliente) :-
    distinct(Cliente, (cliente(Cliente), marca(_, Marca),
        not((compro(Cliente, Producto), not(marca(Producto, Marca)))))).
```
- **Se lee:** "**No existe ALGÚN** producto que compró **ESE** cliente y que **no** sea de **ESA** marca".
- Adentro del `not`, `Producto` está libre, así que significa "alguno". Justo lo que queremos.
- El `distinct` va porque sin él aye sale **4 veces**: `cliente/1` la da 2 veces y `marca(_, Marca)` da laSerenisima 2 veces, 2 × 2 = 4.

Las dos dan `[aye]`.

### Equivalencia `forall` ↔ `not`

> `forall(A, B)` es lo mismo que `not((A, not(B)))`
> "Para todo A se cumple B" = "No existe un A que no cumpla B"

Si te piden pasar de uno al otro, lo que ligás antes **no cambia**. Solo cambia cómo escribís el "para todos". Ojo con los paréntesis: el `not((` abre 2 y el `not(` de adentro abre 1, así que cerrás 3.

---

## 9. "Al menos uno de cada uno"

**Lo reconocés:** "hay al menos una de **cada** tipo", "cubre **todos** los estados".

El generador de lo que se recorre va **adentro** del `forall`, en la primera parte, y lo que se exige es una consulta existencial.

```prolog
predicado :- forall(cadaTipo(T), existeAlgunoDe(T)).
```

**Ejemplo (barricas):** "todos los estados posibles tienen al menos una barrica".
```prolog
todosLosEstadosConBarricas :-
    forall(maduracionPosible(Maduracion), barrica(_, _, Maduracion)).
```
Da `false`: enEvolucion no tiene barricas.

---

## 10. Cantidad → `findall` + `length`

**Lo reconocés:** "**cuántos**", "cantidad", "número de".

```prolog
cantidad(X, Cantidad) :-
    generador(X),
    findall(Algo, relacion(X, Algo), Lista),
    length(Lista, Cantidad).
```

**Ejemplo (barricas):**
```prolog
cantidadDeBarricas(Maduracion, Cantidad) :-
    maduracionPosible(Maduracion),
    findall(Nota, barrica(Nota, _, Maduracion), Barricas),
    length(Barricas, Cantidad).
```
- Para **contar**, no importa qué anotás en la lista (la nota, la intensidad): importa cuántos hay.
- enEvolucion da **0**: el `findall` da `[]` (**no falla**) y `length([], 0)`.

**Trampa:** sin generador, el `findall` **mezcla** a todos.

---

## 11. Suma / total → `findall` + `sumlist`

**Lo reconocés:** "**total**", "suma", "sumatoria".

**Ejemplo (festival):**
```prolog
duracionTotal(Banda, Total) :-
    banda(Banda, _),
    findall(Minutos, (show(Banda, _, Formato), duracion(Formato, Minutos)), ListaMinutos),
    sumlist(ListaMinutos, Total).
```
- **Dos objetivos** dentro del `findall` → van **entre paréntesis**. `Formato` es el puente: el primero la liga y el segundo la usa.

**`duracion/2` sale por pattern matching** sobre la forma del functor (una cláusula por cada tipo de show; ver patrón 16):
```prolog
duracion(acustico(Minutos), Minutos).
duracion(electrico(Minutos, _), Minutos).
duracion(conInvitados(Minutos, _), Minutos).
```
Se lee: "la duración de un show acústico **de** `Minutos` minutos **es** `Minutos`". El primer argumento es el **molde** del functor, y al unificar el molde, la variable `Minutos` queda ligada con el número que estaba adentro. El segundo argumento lo devuelve.

**A mano**, con por ejemplo `show(losPiojos, principal, acustico(60))` y `show(losPiojos, secundario, electrico(90, alto))`:

| `show` encuentra… | `Formato` queda | `duracion(Formato, Minutos)` matchea con… | `Minutos` |
|---|---|---|---|
| 1er show | `acustico(60)` | `duracion(acustico(Minutos), Minutos)` → `Minutos = 60` | 60 |
| 2do show | `electrico(90, alto)` | `duracion(electrico(Minutos, _), Minutos)` → `Minutos = 90` | 90 |

El `findall` anota `[60, 90]` y `sumlist` da `150`. El `findall` no sabe qué tipo de show es: le pregunta `duracion` a cualquiera y cada cláusula responde por su forma. Ahí está el polimorfismo.

- Banda sin shows → `sumlist([], 0)` → **0 solo**. No hace falta nada especial.

**Trampa:** `ListaMinutos == [], Total is 0, sumlist(...)` → la coma es **Y**: solo funciona con la lista vacía.

---

## 12. Promedio (y "si no hay, debe fallar")

**Lo reconocés:** "**promedio**". Leé qué pide el enunciado para el caso vacío.

**Ejemplo (barricas):**
```prolog
promedioIntensidad(Maduracion, Promedio) :-
    maduracionPosible(Maduracion),
    findall(Intensidad, barrica(_, Intensidad, Maduracion), Intensidades),
    Intensidades \= [],                           % "si no hay barricas, debe fallar"
    sumlist(Intensidades, Total),
    length(Intensidades, Cantidad),
    Promedio is Total / Cantidad.
```

| El enunciado dice para el caso vacío... | Qué hacés |
|---|---|
| "da 0" | Nada: `sumlist`/`length` ya dan 0 |
| "debe fallar" | `Lista \= []` (porque `findall` no falla solo) |

Además, el `\= []` evita dividir por 0.

---

## 13. El mayor / el máximo (con empates)

**Lo reconocés:** "el **mayor**", "mayor o igual que **cualquier otro**", "si empatan, todos".

```prolog
elMayor(X) :-
    valor(X, Valor),
    forall(valor(_, OtroValor), Valor >= OtroValor).
```

**Ejemplo (barricas):**
```prolog
maduracionConMayorPromedio(Maduracion) :-
    promedioIntensidad(Maduracion, Promedio),
    forall(promedioIntensidad(_, OtroPromedio), Promedio >= OtroPromedio).
```
- `>=` y no `>`: así los que **empatan** cumplen todos. Además, el `forall` también se compara consigo mismo (`90 >= 90`).
- "Solo los que tienen barricas" sale solo, porque `promedioIntensidad` falla para los vacíos.

---

## 14. "Al menos 2 distintos"

**Lo reconocés:** "al menos **2**", "más de uno", "dos … distintos".

```prolog
predicado(Grupo) :-
    distinct(Grupo, (
        x(Uno, Grupo),  condicion(Uno),
        x(Otro, Grupo), condicion(Otro),
        Uno \= Otro                           % al final: las dos ya ligadas
    )).
```

**Ejemplo (festival):** un género es popular si al menos 2 bandas distintas tienen algún show en el principal.
```prolog
generoPopular(Genero) :-
    distinct(Genero, (
        banda(Banda, Genero),
        banda(OtraBanda, Genero),
        show(Banda, principal, _),
        show(OtraBanda, principal, _),
        Banda \= OtraBanda
    )).
```

**Por qué el `distinct`:** sin él, rock sale **4 veces**.

| # | Banda | OtraBanda | Show de Banda | Show de OtraBanda |
|---|---|---|---|---|
| 1 | losPiojos | soda | eléctrico | invitados |
| 2 | losPiojos | soda | acústico | invitados |
| 3 | soda | losPiojos | invitados | eléctrico |
| 4 | soda | losPiojos | invitados | acústico |

Son 2 órdenes del par × 2 shows de losPiojos. Prolog da **una respuesta por cada forma de demostrar**.

**Trampa:** `\=` al principio, con las variables libres → siempre falla.

---

## 15. "Al menos N distintos" (N ≥ 3)

**Lo reconocés:** "al menos **3**", "más de N".

```prolog
predicado(X) :-
    generador(X),
    findall(Y, distinct(Y, relacion(X, Y)), Lista),
    length(Lista, Cantidad),
    Cantidad >= N.
```

**Ejemplo (clanes):**
```prolog
cantidadSuficienteDeAliados(Clan) :-
    clan(Clan, _, _),
    findall(Aliado, distinct(Aliado, estanAliados(Clan, Aliado)), Aliados),
    length(Aliados, Cantidad),
    Cantidad >= 3.
```
- `distinct` por "clanes **distintos**": que no cuente dos veces al mismo.
- **Este patrón también sirve para 2.** Si no te acordás del patrón 14, usá este.

---

## 16. Polimorfismo con functores

**Lo reconocés:** el dato tiene **varias formas** (`cerveza(...)`, `vino(...)`, `coca`; `acustico(...)`, `electrico(...)`), o te preguntan "¿usa polimorfismo?".

**Cómo escribirlo:** en lugar de la variable (`tieneAlcohol(Bebida)`), escribí **una cláusula por cada forma**. Para cada una preguntá:
- **Depende de algo** → regla con condición.
- **Siempre** → hecho.
- **Nunca** → no se escribe (universo cerrado).

**Ejemplo (bebidas):**
```prolog
tieneAlcohol(cerveza(_, _, Alcohol)) :- Alcohol > 0.   % depende
tieneAlcohol(vino(_, _)).                              % siempre
                                                       % coca: nunca → no se escribe
```

**Ejemplo (festival):**
```prolog
duracion(acustico(Minutos), Minutos).
duracion(electrico(Minutos, _), Minutos).
duracion(conInvitados(Minutos, _), Minutos).
```

**Se usa sin saber qué forma tiene** (ahí está el polimorfismo): `forall(toma(P, Bebida), tieneAlcohol(Bebida))`.
**Ventaja:** una bebida nueva = **agregar** una cláusula, sin tocar `tieneProblemas`.
**No es polimorfismo:** un `findall` distinto para cada tipo (la versión del parcial con `cerveza` por un lado y `vino` por otro).

---

## 17. Recursividad

**Lo reconocés:** "ancestro", "conectado a través de", "camino", cadenas de longitud desconocida.

```prolog
ancestro(Ancestro, Persona) :- progenitor(Ancestro, Persona).          % caso base
ancestro(Ancestro, Persona) :-
    progenitor(Ancestro, Intermedio),                                   % primero un hecho finito
    ancestro(Intermedio, Persona).                                      % después la llamada recursiva
```

**Trampa:** la llamada recursiva **primero** → loop infinito.

---

## 18. Smells → refactor (para "mejorá" o "¿es declarativa?")

| Ves esto | Problema | Reemplazalo por |
|---|---|---|
| `findall` + `length` + `> 0` | Cuenta solo para ver si hay alguno | Consulta común (patrón 4) |
| `findall` + `length` == 0 | Cuenta para ver si no hay ninguno | `not` (patrón 5) |
| `findall` + `member` | Arma la lista y la vuelve a desarmar | Consulta directa |
| Varios `findall` + `length` comparados (`CTs is CCs + CVs`) | Un "todos" disfrazado de cuenta | `forall` (patrón 6) |
| Un `findall` por cada tipo | No es polimórfico | Predicado con una cláusula por tipo (patrón 16) |
| `not((p, not(q)))` | Doble negación, difícil de leer | `forall(p, q)` |

**Ejemplo:** `tieneProblemas` con tres `findall` y `CTs is CCs + CVs`. No es declarativa (cuenta), no es polimórfica (un `findall` por tipo) y no es inversible (no tiene generador) → patrones 3 + 6 + 16.

**Detalle de `is`:** si la izquierda **ya está ligada**, no asigna: **compara** (`2 is 0 + 1` → `false`).

---

## 19. Plantillas de respuesta

**"Analizá la inversibilidad de X":**
> X es [completamente / no] inversible respecto de [argumento]. [Si es: "lo liga el generador `___` antes de `___`". Si no es: "llega libre a `___` (not/forall/findall/is), que necesita la variable ligada"]. [Si no es: "se corrige agregando el generador `___` antes"]. Ejemplo: `?- X(Var).` da `___`.

**"Detectá errores":** recorré línea por línea:
- ¿Esta variable ya está ligada acá?
- ¿El `forall` dice lo mismo que el enunciado? ("para cada ___, tiene que ___")
- ¿Qué pasa si no hay ningún caso?
- ¿Se pueden repetir resultados?
- ¿Cuenta lo que el enunciado dice que hay que contar?

Cada error lleva: **qué está mal + dónde + qué consecuencia tiene**.

**"¿Qué responde la consulta?":** rastreala paso a paso: qué se liga, qué da cada `findall` (listas), y si algún `is`/comparación recibe algo libre.
