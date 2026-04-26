# Arrays: Introduction

## What Is an Array?

An array is a collection of values stored in order.

Example:

```python
marks = [80, 95, 72, 60]
```

This list has 4 values.

## Index

Each value has a position called an index.

Python indexes start from `0`.

```text
marks = [80, 95, 72, 60]
index    0   1   2   3
```

So:

```python
marks[0]  # 80
marks[1]  # 95
```

## Common Operations

### Read

```python
numbers = [10, 20, 30]
print(numbers[0])
```

### Update

```python
numbers[1] = 99
print(numbers)
```

### Add

```python
numbers.append(40)
```

### Remove

```python
numbers.remove(20)
```

### Loop

```python
for number in numbers:
    print(number)
```

## Why Arrays Matter

Many DSA problems are built on arrays:

- Finding the biggest or smallest value
- Searching for a value
- Counting items
- Reversing values
- Finding duplicates
- Finding pairs that match a target

## Beginner Mental Model

Think of an array like a row of boxes.

Each box has:

- A position
- A value

Your job is to learn how to move across the boxes carefully.

## Today's Focus

Practice:

- Creating a list
- Reading by index
- Updating values
- Looping through values
- Finding sum, maximum, and minimum
