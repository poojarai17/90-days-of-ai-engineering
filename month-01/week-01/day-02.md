# Day 2 — Built-ins study material (partial)

## Types and numbers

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

