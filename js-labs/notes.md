# Week 4: Functions, scope, Math/Dates, closures

## Functions
- return gives a value back; console.log only shows it  → returns undefined
- arrow with { } needs return; without { } it returns automatically
- default param applies ONLY for undefined ("" and 0 are real values)
- pure = same input → same output + no side effects

## Scope
- inside sees outside; outside never sees inside (→ ReferenceError)
- let/const inside = NEW variable (outer untouched)
- no keyword inside = CHANGES the outer variable
- const/let used before their line → TDZ error, and the whole script stops

## Math & Dates
- toFixed → STRING (display only); roundMoney = Math.round(x*100)/100 → number
- floor = always smaller (-3.2 → -4); ceil = always bigger (-3.2 → -3)
- Math.max(x, 500) = AT LEAST 500 · Math.min(x, 0.3) = AT MOST 0.3
- months are 0-based (10 = November); getDate = day of month, getDay = weekday
- setDate mutates → copy first with new Date(date)

## Functions as values
- fn = the function itself · fn() = its result
- callback = a function you GIVE to another function
- factory = (setting) => (input) => ...  (returns a new function)
- closure = a function that remembers variables from where it was created 🎒
- private state: let inside the factory, the inner function updates + returns it

# Day 25: Arrays

- array = one variable, an ordered list of values: ["a", "b", "c"]
- index starts at 0 · last item = arr[arr.length - 1] · arr[arr.length] → undefined
- length is a property (no ())
- const array: the name can't point to a new array, but the contents CAN change

## Add / remove (they CHANGE the original array)
| | start | end |
| add (returns NEW LENGTH) | unshift | push |
| remove (returns the ITEM) | shift | pop |

## Loops
- need the index (i + 1, parallel arrays)  → for (let i = 0; i < arr.length; i++)
- only the values                          → for (const item of arr)
- always < arr.length, never <=  (off-by-one)

## Parallel arrays
- ITEMS[i] goes with PRICES[i] → loop with an index, return as soon as it matches
- a return inside the loop = "found it, stop" (on purpose)

## Still slipping
- no keyword inside a function → CHANGES the outer variable (stock = stock - 1 → 4)

# Day 26: Search, slice, sort

## Searching
- includes(x)  → true/false (EXACT item; capitals count)
- indexOf(x)   → index, or -1
- find(cb)     → the FIRST item where cb returns true, or undefined (stops there)
- findIndex(cb)→ its index, or -1
- find(...) ?? "Not found"  → a default when nothing matches
- array.includes = exact item · string.includes = contains text

## slice vs splice
- slice(start, end) → a COPY of a piece · end NOT included · original unchanged
  slice(2) = from index 2 to the end · slice() = a full copy
- splice(start, count) → REMOVES from the original · returns the removed items IN AN ARRAY
  splice(i, 1)[0] = the removed item itself

## Strings ↔ arrays
- "a-b".split("-") → ["a", "b"]  (pieces are strings)
- ["a", "b"].join("-") → "a-b"
- pattern: split → change each piece → join

## Sorting
- sort() with no callback sorts as TEXT → [1, 10, 100, 9] ❌
- numbers: sort((a, b) => a - b) ascending · (b - a) descending
- sort and reverse MUTATE → copy first: list.slice().sort(...)

## Mutate: push pop shift unshift splice sort reverse
## Don't mutate: slice includes indexOf find findIndex join

# Day 27: map, filter, forEach

## What do I want back?
| I want...                          | Use        | Returns                     |
| every item transformed             | map        | new array, SAME length      |
| all items that pass a test         | filter     | new array (or [] if none)   |
| the first item that passes         | find       | item (or undefined)         |
| to DO something with each item     | forEach    | undefined (always)          |
| a loop I can stop early            | for/for...of | —                         |

## Rules
- the callback MUST return: (n) => n * 2  or  (n) => { return n * 2; }
  braces without return → [undefined, undefined, ...]
- the callback can take the index: (item, i) => `${i + 1}. ${item}`
- map / filter don't mutate the original
- chain: list.filter(...).map(...).join(...)  → filter FIRST
- nothing can be chained after forEach

## Don't use forEach to...
- build a new array (use map / filter)
- get a value back (it returns undefined)
- stop early (it can't break)

## Traps
- "a" + 0 → "a0" (string + number = concatenation)
- fn.length = its number of parameters → call it first: fn(args).length

# Day 28: reduce, some, every

## reduce → many values into ONE
list.reduce((acc, item) => NEW acc, initialValue)
- acc = the running result · item = the current one
- whatever the callback RETURNS becomes the next acc
- ALWAYS give the initial value: [].reduce(...) without it → TypeError
- start with: 0 to add · 1 to multiply · "" to build text
- sum:   (acc, n) => acc + n, 0
- count: (count, x) => test ? count + 1 : count, 0
- max:   (max, n) => n > max ? n : max, 0

## some / every → true or false
- some  = at least one passes? (stops at the first true)  · [] → false
- every = all of them pass?    (stops at the first false) · [] → true
- find returns the ITEM; some returns true/false

## Chains
list.filter(...).map(...).reduce(..., 0)
filter with index: amounts.filter((a, i) => cats[i] === "Web")

## Traps
- never put a line break right after return (ASI → undefined)
- validate the type first: typeof n === "number" && n > 0
- average = total(list) / length, with a guard for []

# Day 29: 2-D arrays, reference vs value

## 2-D arrays (tables)
- table[row][col] → read left to right: table[1] = row 1, then [0] = its first cell
- table.length = rows · table[0].length = columns
- per ROW: table.map((row) => ...)    (a row is an item)
- per COLUMN: loop over column indexes, then over every row → row[i]
- first column: table.map((row) => row[0])

## Reference vs value
- numbers/strings/booleans are COPIED:  let q = p; q = 10 → p unchanged
- arrays share the ADDRESS:             const b = a; b.push(2) → a changed too
- real copy:                            const c = a.slice() → independent
- [5] === [5] → false (different arrays) · a === b → true (same address)
- inside a function: MUTATE (push) → caller changes · REASSIGN (arr = []) → caller doesn't

## Shallow copy trap
- table.slice() copies only the outer array; rows are still shared
- deep copy of a table: table.map((row) => row.slice())

## Pure with arrays
- copy → change the copy → return the copy (never touch the parameter)

## Loop keywords
- return = exit the FUNCTION · break = exit the LOOP · continue = skip THIS pass

# Week 5: Arrays

## Basics
- index from 0 · last = arr[arr.length - 1] · loop with <, never <=
- push/unshift → new LENGTH · pop/shift → removed ITEM (all mutate)
- for = need the index · for...of = values only

## Search
- includes → true/false (exact) · indexOf → index or -1
- find → first ITEM or undefined · findIndex → index or -1
- some / every → TRUE/FALSE (not the item!)

## Copy / cut
- slice(start, end) → copy, END EXCLUDED · slice(n) = from n to the end · slice() = full copy
- splice(i, count) → REMOVES from the original, returns an array → [0]

## Transform / combine
- map → same length · filter → all that pass (or []) · forEach → undefined
- reduce((acc, x) => NEW acc, initial) → one value
  sum: acc + x, 0 · count: test ? acc + 1 : acc, 0 · max: x > acc ? x : acc, 0
- sort((a, b) => a - b) ascending · b - a descending · copy first: list.slice().sort(...)
- Math.max needs separate numbers → for an array use the reduce max

## Patterns
- unique values: list.filter((x, i) => list.indexOf(x) === i)
- group with parallel arrays: amounts.filter((a, i) => labels[i] === label)
- rank parallel arrays: sort the INDEXES, then map each index to its text
- don't hard-code: build lists from the data

## Reference vs value
- numbers are COPIED: let y = x; y = 8 → x unchanged
- arrays share the ADDRESS: b = a → same array · slice() → a real copy
- [1] === [1] → false

# Day 31: Objects

- object = ONE thing with named values: { name: "Ana", rate: 450 }
- property = key: value · typeof {} → "object"
- array = list by POSITION · object = one thing by NAME

## Reading
- obj.name        → the usual way
- obj["full name"]→ keys with spaces
- obj[key]        → key stored in a variable (obj.key looks for a literal "key"!)
- missing → undefined · nested: obj.address.city · obj.tags[0]
- obj.missing.x → TypeError (can't read from undefined)

## Changing (const objects CAN change)
- add/update: obj.phone = "..." · delete obj.active
- objects are references: b = a → same object · {a:1} === {a:1} → false

## Methods
name() {                       ← shorthand: NO => and NO arrow
  return this.price * 1.16;    ← this = the object BEFORE the dot
},
- call it: obj.name()  · obj.name (no ()) = the function itself
- arrows are fine INSIDE a method (reduce callbacks), never AS the method
- reuse other methods: this.totalHours()

# Day 32: Iterating objects + arrays of objects

## Looping over an object
for (const key in obj) {
  obj[key]          ← BRACKETS (key is a variable) — obj.key looks for "key"!
}
- for...in → KEYS of an object · for...of → VALUES of an array

## Object.* (turn an object into arrays → use any array method)
- Object.keys({a:1, b:2})    → ["a", "b"]       · .length = number of properties
- Object.values({a:1, b:2})  → [1, 2]           · sum with reduce
- Object.entries({a:1})      → [["a", 1]]       · an array OF pairs: entry[0] key, entry[1] value
- Object.fromEntries([["a", 1]]) → {a: 1}       · back to an object

## Arrays of objects
- list[1].amount → index first, then name
- for (const sale of list) { sale.amount }
- one field from each: list.map((x) => x.name)

## Grouping into a summary object
const totals = {};
for (const sale of list) {
  const key = sale[field];                     ← any field, chosen by a variable
  totals[key] = (totals[key] ?? 0) + sale.amount;
}
- first time: undefined ?? 0 → creates it · next times: adds to it
- count instead of sum: + 1

## Keep the best so far
let best = ""; let max = 0;
for (const entry of Object.entries(obj)) {
  if (entry[1] > max) { max = entry[1]; best = entry[0]; }
}

# Day 33: Destructuring = take values OUT into variables

## Objects → by NAME
const { name, rate } = client;          // same as: const name = client.name; ...
const { email } = client;               // missing → undefined
const { name: clientName } = client;    // RENAME with a colon
const { phone = "No phone" } = client;  // DEFAULT with =  (only if undefined! 0 / "" are kept)
const { address: { city } } = client;   // NESTED: mirror the shape (creates only city)

## Arrays → by POSITION
const [first, second] = list;
const [a, , c] = list;                  // skip with an empty slot
for (const [key, value] of Object.entries(obj)) { ... }

## In parameters (ONE arrow, the shape IS the parameter)
const label = ({ name, company }) => `${name} (${company})`;
const f = ({ name, phone = "No phone", address: { city } }) => ...
⚠️ two arrows in a row = a factory (returns a function)

## In callbacks (parentheses required!)
list.map(({ product }) => product)
list.filter(({ amount }) => amount > 1000)
list.reduce((acc, { amount }) => acc + amount, 0)
- variable field → still brackets: list.filter((s) => s[field] === value)

