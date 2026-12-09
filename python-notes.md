# Python Foundations Notes (Module 1, Lessons 1.1 to 1.6)

Part of my 90-day data freelancing plan. Every example below was run on my own machine.

---

## 1.1 Variables and data types

| Type | Example | Notes |
|---|---|---|
| `str` | `"5"` | Text. `"5" + "5"` gives `"55"` |
| `int` | `5` | Whole number |
| `float` | `5.0` | A decimal point makes it a float |
| `bool` | `True` | Only `True` or `False` |

- `=` assigns. `type(x)` shows the type.
- `int + float` always gives a `float`.
- `print()` hides quotes, so a string and a number can look identical. Check with `type()`.

## 1.2 Type conversion

```python
float("12.90")   # 12.9
int("3")         # 3
str(250)         # "250"
```

- `int("12.90")` raises `ValueError`. `int()` on text only accepts whole-number text.
- `float()` accepts digits, one `.`, an optional `+`/`-`, and **surrounding whitespace** (`" 12.9 "` works).
- It rejects commas, letters and spaces inside the number: `"1,250.50"`, `"RM12"`, `"12 90"`.
- Conversion returns a new value. It doesn't change the original variable.

## 1.3 String methods

```python
raw = "  RM 1,250.50  "
price = float(raw.strip().replace("RM ", "").replace(",", ""))   # 1250.5
```

- Strings are **immutable**. Methods return a new string, so save the result.
- Methods can be chained and run left to right.

## 1.4 Lists and loops

```python
cleaned = []
for p in raw_prices:
    cleaned.append(float(p.strip().replace("RM ", "").replace(",", "")))
print(sum(cleaned))
```

- `for x in items:` repeats the indented block once per item.
- `.append()` is a **method**: `value.name()`. `sum()` and `len()` are **functions**: `name(value)`.
- Dot test: look at what is to the left of the dot. A value means a method.
- `sum(iterable, start=0)` returns the total, so no pre-made variable is needed.

## 1.5 Conditionals

```python
if price >= 10:
    total += price
else:
    skipped += 1
```

- `==` compares and `=` assigns. Writing `if x = 10` gives a `SyntaxError`.
- Python runs only the first branch that is true.
- Always ask what else can land in the `else` branch (negatives, zeros, junk values).

## 1.6 Dictionaries

```python
row = {"shop": "Kedai Ali", "price": 12.9}
row["price"]            # 12.9
row["qty"]              # KeyError: 'qty'
row.get("qty", 0)       # 0   (safe lookup with a default)
row.get("qty")          # None
for k, v in row.items():   # each pass gives one (key, value) pair
    print(k, v)
```

**The key rule:** to group things, the key must be whatever **repeats** across rows (customer name, category), not what is unique (id, amount).

**Total per group:**
```python
totals[name] = totals.get(name, 0) + amount
```
Python evaluates the right side first, then stores the result back in the same box.

**Count per group:** same line, but `+ 1`.

**Find the highest total (loop version):**
```python
best_category = None
best_total = float("-inf")
for category, total in category_total.items():
    if total > best_total:
        best_total = total
        best_category = category
```

**One-liner:**
```python
best_category = max(category_total, key=category_total.get)
```
`max(some_dict)` compares the **keys**, not the values.

---

## Mistakes I made (so I don't repeat them)

1. Guessed outputs without running the code. Run first when unsure.
2. Treated `"qty"` as a variable. Quotes make it a label (a string).
3. Used the **unique** value as a key, so nothing accumulated.
4. `max = -999` replaced the built-in `max`. Never name variables `max`, `min`, `sum`, `list`, `dict`, `str` or `type`.
5. Started a running maximum at `0` or `-999` (magic numbers). Use the first real value or `float("-inf")`.
6. A right-looking answer is not a right answer. Check with different data (e.g. change `tea` to `30.0`).

## Status

- Completed: 1.1 to 1.6
- In progress: Exercise E (messy customer data)
- Next: 1.7 Functions, 1.8 Errors and try/except, 1.9 Files, 1.10 Mini-project
