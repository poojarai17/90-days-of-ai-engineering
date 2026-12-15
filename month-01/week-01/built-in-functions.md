# Essential Python built-ins — Week 1 reference

A built-in is available without an import. Some callable built-ins, such as int and list, are types rather than ordinary functions. Study each group only after its corresponding day's prerequisite concepts. Examples are independent; run them in a script or REPL. Syntax below is simplified where overloads exist. A parameter is a named input in a definition; an argument is a value supplied when calling it. Optional defaults apply when omitted. A return value is the result supplied back to the caller; displayed output is different.

## Day 1 — Input and output

### `print(*objects, sep=' ', end='\n', file=None, flush=False)`

Displays objects as text; returns None. sep separates objects, end follows the last object, file selects a writable text stream (default standard output), flush=True requests immediate flushing.

```python
print('AI', 'ML', sep=' / ')
```

Expected: AI / ML

Common pitfall: print does not return the displayed string.

### `input(prompt='')`

Displays an optional prompt and reads a line; returns a string without its trailing newline.

```python
name = input('Name: ')
print(name)
```

Expected: If you enter Alice, prints Alice.

Common pitfall: Numeric input is still text; convert explicitly. EOF raises EOFError.

## Day 2 — Types and numbers

### `type(object)`

Returns the object's type.

```python
print(type(3))
```

Expected: <class 'int'>

Common pitfall: Use isinstance for subclass-aware checks.

### `isinstance(object, classinfo)`

Returns whether an object belongs to a type or its subclasses.

```python
print(isinstance(3, int))
```

Expected: True

Common pitfall: bool is a subclass of int.

### `int(x=0)`

Converts a number or integer string to an integer.

```python
print(int('25'))
```

Expected: 25

Common pitfall: int('2.5') raises ValueError; int(2.9) truncates.

### `float(x=0)`

Converts a number or numeric string to floating point.

```python
print(float('2.5'))
```

Expected: 2.5

Common pitfall: Decimal fractions may be approximate.

### `str(object='')`

Returns a text representation.

```python
print(str(25) + ' tokens')
```

Expected: 25 tokens

Common pitfall: Conversion is not serialization.

### `bool(x=False)`

Returns truth value.

```python
print(bool('False'))
```

Expected: True

Common pitfall: Nonempty strings are truthy.

### `abs(x)`

Returns absolute value.

```python
print(abs(-5))
```

Expected: 5

Common pitfall: For complex numbers returns magnitude.

### `round(number, ndigits=None)`

Rounds to requested decimal precision.

```python
print(round(2.5), round(3.5))
```

Expected: 2 4

Common pitfall: Ties round to even; floats may be approximate.

### `id(object)`

Returns identity integer, unique during object lifetime.

```python
x = []
y = x
print(id(x) == id(y))
```

Expected: True

Common pitfall: IDs may be reused after object destruction.

## Day 3 — Iteration

### `range(start, stop, step=1) / range(stop)`

Creates an immutable integer sequence; stop excluded.

```python
for i in range(3):
    print(i)
```

Expected: 0, 1, 2 on separate lines

Common pitfall: Step cannot be zero.

### `enumerate(iterable, start=0)`

Yields index/value pairs; start controls first index.

```python
for i, x in enumerate('ab'):
    print(i, x)
```

Expected: 0 a, then 1 b

Common pitfall: Returns an iterator, not a list.

### `zip(*iterables, strict=False)`

Yields tuples of corresponding items.

```python
for a, b in zip('ab', 'xy'):
    print(a, b)
```

Expected: a x, then b y

Common pitfall: Stops at shortest input by default; strict=True rejects unequal lengths.

## Day 4 — Collections and aggregation

### `len(s)`

Returns number of items.

```python
print(len([1, 2, 3]))
```

Expected: 3

Common pitfall: Not all iterators have a length.

### `list(iterable=())`

Creates a mutable ordered list.

```python
print(list('ab'))
```

Expected: ['a', 'b']

Common pitfall: A list copy is shallow.

### `tuple(iterable=())`

Creates an immutable sequence.

```python
print(tuple('ab'))
```

Expected: ('a', 'b')

Common pitfall: Contained objects may be mutable.

### `set(iterable=())`

Creates a collection of distinct hashable items.

```python
print(len(set([1, 1, 2])))
```

Expected: 2

Common pitfall: Do not rely on set iteration order.

### `dict(mapping_or_pairs=())`

Creates a key-value mapping.

```python
print(dict([('a', 1)]))
```

Expected: {'a': 1}

Common pitfall: Keys must be hashable.

### `min(iterable, *, key=None)`

Returns smallest item; also accepts multiple positional values.

```python
print(min([3, 1, 2]))
```

Expected: 1

Common pitfall: Empty iterable raises ValueError unless default is supplied.

### `max(iterable, *, key=None)`

Returns largest item; also accepts multiple positional values.

```python
print(max([3, 1, 2]))
```

Expected: 3

Common pitfall: Empty iterable raises ValueError unless default is supplied.

### `sum(iterable, start=0)`

Adds items to start value.

```python
print(sum([1, 2, 3]))
```

Expected: 6

Common pitfall: Use join for strings.

### `sorted(iterable, *, key=None, reverse=False)`

Returns a new sorted list.

```python
print(sorted([3, 1, 2]))
```

Expected: [1, 2, 3]

Common pitfall: Does not mutate input; sorting is stable.

### `any(iterable)`

Returns True if any item is truthy.

```python
print(any([False, True]))
```

Expected: True

Common pitfall: Empty iterable returns False; short-circuits.

### `all(iterable)`

Returns True if every item is truthy.

```python
print(all([True, False]))
```

Expected: False

Common pitfall: Empty iterable returns True; short-circuits.

## Day 5 — Inspection

### `dir(object)`

Returns a list of available attribute names; without object lists names in current scope.

```python
print('upper' in dir('abc'))
```

Expected: True

Common pitfall: Not a guaranteed exhaustive inventory.

### `help(object)`

Displays interactive documentation.

```python
help(len)
```

Expected: Documentation for len; formatting varies.

Common pitfall: Displays help rather than returning documentation text.

## Day 7 revision
Predict outputs before running; explain return values, mutation, short-circuiting, iterator exhaustion and type conversion. Practice choosing built-ins rather than implementing unnecessary loops.

[Official built-in reference](https://docs.python.org/3/library/functions.html)
