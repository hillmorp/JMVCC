# Types of variables, fields and function results
Optional types: `game names: text[] = []`, `var m: map<text, number> = {}`, `function f(): text`; what a type promises, which writes are compile errors, unset typed variables, names with placeholders, where a type is only a promise; the kind at run time: `x is text`, `type_of(x)`. Open when the code declares types, checks a kind or the compiler says `type-mismatch` / `kind-guessed` / `is-type`.

## Declaring
```js
game names: text[] = ["esh", "kere"]       // type after the name, as in parameters
save %player%_kills: number                 // no value: no code at all, only the promise
local cache: map<text, number> = {}
var pos: location = value::location
var grid: number[][] = [[0, 0], [0, 0]]
const MAX: number = 5
struct Run { hp: number = 20, name: text, bag: item[], phase: Phase }
function longest(names: text[]): text { ... }   // result type after the parentheses
```
- Scope words: `game x` / `save x` / `local x` / `line x` declare a variable of that scope (`var x` — the plain one of this
  code). The older `game var x`, `save var x`, `local var x`, `line var x` mean exactly the same and still work.
- Types: `number`, `text`, `bool` (yes / no: 1 / 0), `list`, `map`, `vector`, `location`, `item`, `sound`, `particle`,
  `potion`, your own `enum`. A list of T — `T[]` (`text[]`, `number[][]`); a map — `map<K, V>` with K `text` or `number`
  (`map<text, number>`, `map<text, text[]>`). Plain `list` / `map` say nothing about the items; `any` is allowed inside
  (`any[]` = `list`, `map<text, any>`).
- A type is optional. Without one the kind comes from the value and the writes, as always (`var n = 5`, `var l = []`).
  Types exist only in the compiler: no action is added, the JSON is the same with and without them.
- One name — one type: a second declaration with another type is an error (`var` lives in its whole event / function,
  there are no block scopes; `game` / `save` — in the whole file and its imports). Declaring again without a type keeps it.
  In a group every name has its own type: `var a: number, b: number` (`var a, b: number` types only `b`).

## What a type does
- Methods and `x[k]` are picked by the type: `t.length()` on `t: text` is the text length, `m[k]` on `m: map` is a map
  read even with a number key — no `kind-guessed`, no `ambiguous-method-type`, also after `append` and inside loops.
- Items have their type: `for (n in names)`, `names[i]`, `m[k]`, `m.values()` of `text[]` / `map<text, text>` are texts
  (`n.length()` is the text length); keys of `map<text, V>` are texts in `for (k, v in m)` and `m.keys()`. Nested too:
  with `g: text[][]` the row `g[0]` / `for (row in g)` / `var row = g[0]` is a `text[]` (`g[0][0].length()` — text length).
- A write of another kind in YOUR code is the compile error `type-mismatch`: `x = [1]` for `x: text`, `n = t.split(",")`
  for `n: number`, `t += 1` for a text (`t = "${t}1"`), a loop variable or `catch (e)` reusing the name of a typed variable
  of another kind, `names.append(5)` / `names[0] = 5` for `text[]`, `prices["x"] = "a"` / `prices[5] = 1` for
  `map<text, number>`, `var i: item = sound(...)`, `t[0]` on a text (`t.get_char_at(0)`), a typed variable passed as a list /
  map argument of an action. The message names the declaration (`объявлена main.jc:3`).
- Also checked: the result of `l.map(...)` / `l.filter(...)` and `l.extend(other)` against the item type, nested
  literals (`var w: text[][] = [[1]]`), `names[0] += 1` on `text[]`, results of actions with one sure kind
  (`var t: text = p.x`, `var n: number = std::mmss(5)`), and a search that can never succeed: `5 in names` for `text[]`,
  `prices["a"]` for `map<number, text>`.
- Rows of `T[][]`: `grid.append([1, 2])` adds the NUMBERS 1 and 2 (a literal is the list of values) — an error for
  `number[][]`; a row is `grid.append([[1, 2]])` or a list variable `grid.append(row)`.
- A value whose kind the compiler cannot see (an event value without a kind, an untyped parameter, `m[k]` of an untyped map)
  is accepted silently: the type is what gets trusted from then on.
- `function f(): text` — every `return` is checked, callers know the kind without looking at the returns
  (`var top = f(); top.length()`, `for (k, v in counts())` with `counts(): map<text, number>`). Not for `return a, b`
  functions and processes; `-> text` is an error (write `: text`).
- A typed parameter keeps its kind inside the body as well. Writing another kind into it
  (`function f(t: text) { t = t.parse_int() }`) is only a `type-mismatch` WARNING (old code did that) — use a new `var`.
  In edition 2 the server also checks a parameter type at every call (→ topic functions-editions); `names: text[]`
  there is a list over menu cells (the body sees a list of texts); `sound` / `particle` / `potion` parameters are typed
  for the body only (the server takes any value).
- `+` stays math: `var full: text = first + last` is an error — write `"${first}${last}"`.

## A typed variable still needs a value
A variable never written is the NUMBER 0 on the server, whatever its type: `l.append(x)` on it does nothing, `m[k] = v` is a
server error, a text prints `0`. So:
- `var l: text[]` used before its first write (the own variable of this code) → warning `typed-unset`: write `var l: text[] = []`
  (`= ""`, `= {}`; `l ??= []` counts as the write). `number` / `bool` / enum need no value (0 is their start). A struct
  field: give it a default (`struct Hero { bag: text[] = [] }`); a map field cannot have one — `h.stats = {}` after `Hero()`.
- `game l: text[]` / `save m: map<text, number>` changed in place while nothing in the code creates it → warning
  `typed-never-created`: `game l: text[] = []`; for save `m ??= {}` in world_start (a `%player%` name — in player_join).

## Names with placeholders
The type belongs to the name with placeholders replaced: `save %player%_kills: number` also types `%killer%_kills`,
`%victim%_kills` and `` `${w}_kills` `` (declare them without a type, the scope word is still needed). Two typed names of
different kinds that can become the same name on the server (`%player%_data: text` and `%player%_%entity%: number`) warn
`typed-names-collide`.

## Where a type is only a promise
The compiler checks the code it sees. A value can still be of another kind when it was written by: another module of the
world, a player (`/env var`), `jmvcc client set`, save data left by an older version of the code (changing the type of a
`save` variable does not convert what is stored), a `ref` parameter without a type, a function called by text
(`code::call_function("f")`), raw `*_raw` values, a placeholder name that matched another variable. No runtime check is
added — where the kind really matters at run time check it: `if (x is list)` (below).

## Checking the kind at run time
```js
if (x is text) { ... }                  // one check variable::is_type ≈7 (a comparison `>` is ≈1)
if (!(x is list)) { x = [] }            // not
var ok = data is map                    // 1 / 0, as any condition; && || ternary work too
match (type_of(v)) {                    // branches by kind: one check per tried kind, no text in between
  "text" -> log("text $v")
  "list", "map" -> log("collection")
  else -> log("other")
}
```
- Kinds: `number text list map location item vector sound particle potion` — the server's own. `"5"` is a text, `[]` a list,
  `{}` a map; a variable never written is the number 0 (`x is number`). A list / map type is `is list` / `is map`:
  `x is text[]` is an error (the items are not checked — that would be a check per item). `bool` / an enum is
  `is number`; `x !is text` (Kotlin) means `!(x is text)`; `string` / `String` / `int` work with a warning.
- A sound is not recognized by the server: `x is sound` is never true (checked in the game), `type_of` of a sound is
  `"unknown"` — warning `is-sound`. Keep the kind yourself (`var kind = "sound"`) or keep sounds in their own variable.
- Free when the answer is known: a literal or a number game value (`value::health is number`) is decided by the
  compiler (warning `is-always`: the check is not needed; other game values stay checked — outside their event or
  without a target they may be empty); in an `inline function` a parameter bound to a literal picks its
  branch at compile time (one body for several kinds, no warning). The optimizer drops the check on a `var` / `line`
  variable whose every write in the module gives one kind (only numbers, `= []`, `= {}`, text constants). `game`,
  `save`, placeholder names, parameters of native functions and event values stay checked: they may come from outside
  (the list in «Where a type is only a promise»).
- `type_of(x)` gives the text `"number"`, `"text"`, `"list"`, `"map"`, `"location"`, `"item"`, `"vector"`,
  `"particle"`, `"potion"` (none of them, a sound too — `"unknown"`). As a value it is a chain of up to 9 checks (≈7 each, frequent
  kinds first) and ~31 blocks — warning `type-of-cost`. `type_of(x) == "text"` compiles to `x is text` (one check), a
  known kind to the text itself, `match (type_of(x))` to checks by kind (arms in any order; several kinds in one arm —
  one flag). So compare or match, do not keep the text.
- From other languages: `typeof x`, `type(x)`, `isinstance(x, str)`, `x instanceof T`, `x.GetType()`, `x is not T`
  are errors pointing here.

## Forms from other languages
`string` / `int` / `float` / `boolean` / `array` / `dict` work with a warning naming the real type; `list<text>` → `text[]`
(warning). Errors with the ready replacement: `List<string>`, `Dictionary<string, int>`, C-style
`game string[] names = [...]` → `game names: text[] = [...]`, `int x = 5` → `var x: number = 5`, `save int x`, `f(int a)`,
`text?`, `text | number`. A loop variable has no declaration: type the collection (`for (x in l)` → `l: text[]`).
Not in the language: unions, nullable types, tuples, generics of your own, lists of structs (`Tower[]`), types of lambdas.
`jmvcc decompile` writes no variable types (the JSON has none).
