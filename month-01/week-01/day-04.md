# Day 4 — Built-ins study material (partial)

## Collections and aggregation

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

