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



## Function return values and side effects

### 1. Return values

A return value is the result a function gives back to its caller. A caller is the code that invokes the function. The return statement ends the current function call and optionally supplies a value.

```python
def add(a, b):
    return a + b

result = add(2, 3)
print(result)
```

**Expected output:** 5

The function calculates a result; the caller decides whether to print, store or reuse it.

### 2. Implicit and explicit None

None is Python's special value representing absence of a value. A function that reaches its end without return, or executes return without an expression, returns None.

```python
def greet():
    print("Hello")

def empty():
    return

print(greet())
print(empty())
```

**Expected output:**

```text
Hello
None
None
```

Writing return None explicitly has the same return value.

### 3. Side effects

A side effect is an observable action or change beyond returning a value, such as printing, changing a shared object, writing a file or updating a database.

```python
def add_item(items, item):
    items.append(item)

numbers = [1, 2]
result = add_item(numbers, 3)
print(numbers)
print(result)
```

**Expected output:**

```text
[1, 2, 3]
None
```

Mutation means changing an existing object. append mutates the list supplied by the caller. The function returns None, but the caller's list changes.

A function can both return a value and produce a side effect.

### 4. Pure and impure functions

A pure function produces the same result for the same inputs and has no observable side effects. An impure function has side effects or depends on changing external state, such as the current time.

```python
def with_item(items, item):
    return items + [item]

original = [1, 2]
updated = with_item(original, 3)
print(original)
print(updated)
```

**Expected output:**

```text
[1, 2]
[1, 2, 3]
```

List concatenation creates a new outer list rather than modifying the original. Nested objects may still be shared; this is not a deep copy.

### 5. Why this matters in production AI systems

Separate calculations from external operations where practical. A scoring function that receives data and returns a score is easier to test than one that also calls a remote API, writes to a database and logs results. Side effects are necessary for real applications; isolate them at clear boundaries rather than banning them. Copying data also has time and memory costs, so intentional mutation can be appropriate.

### 6. Interview questions and practice

- What is the difference between print and return? Print writes output; return passes a result to the caller and ends the function call.
- Does returning None imply a function did nothing? No; it may have performed side effects.
- Is a function that reads the current time pure? No; the same explicit inputs may yield different results.
- Why are pure functions easier to unit test? Their results depend on inputs rather than hidden state or external services.
- Practice: implement a function that normalizes a list of scores without changing the original list. Then write a separate in-place version and explain its return value, mutation and memory trade-offs.
