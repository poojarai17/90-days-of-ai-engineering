# Day 5 — Built-ins study material (partial)

## Inspection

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

