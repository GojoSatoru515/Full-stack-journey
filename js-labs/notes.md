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