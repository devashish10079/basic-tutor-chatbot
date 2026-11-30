# Python fundamentals

## Variables and types

A variable gives a value a name. In Python, `score = 7` assigns the integer 7 to `score`. Strings hold text, integers hold whole numbers, and booleans hold `True` or `False`. You can check a value's type with `type(score)`.

## Lists and dictionaries

A list stores an ordered sequence of items. A list starts at index zero, so `colors[0]` reads the first item. A dictionary stores key-value pairs. For example, if `student = {"name": "Mira"}`, then `student["name"]` gives `"Mira"`.

## For loops

A Python for loop visits each item in an iterable, such as a list or a range. The loop variable receives one item each time. For example, `for number in range(3): print(number)` prints 0, 1, and 2 on separate lines. The stop value passed to `range` is exclusive.

## Conditionals

An `if` block runs when its condition is true. An optional `elif` checks a different condition, and `else` handles the remaining case. For example, `if score >= 50:` runs its body when the score is at least 50.

## Functions and return values

Define a function with `def`, a name, parameters, and an indented body. A `return` statement sends a value back to the caller. For example, `def double(number): return number * 2` defines a function that makes `double(4)` evaluate to 8.
