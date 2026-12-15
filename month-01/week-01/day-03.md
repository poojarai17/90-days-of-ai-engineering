# Day 3 — Built-ins study material (partial)

## Iteration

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

