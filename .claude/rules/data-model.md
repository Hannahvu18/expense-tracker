---
description: Transaction data shape and valid category values — the core domain model
globs: src/**/*.{js,jsx}
---

## Transaction Shape

Each transaction object must conform to:

```js
{
  id:          string | number,   // unique identifier
  description: string,
  amount:      number,            // always a number, never a string
  type:        "income" | "expense",
  category:    string,            // one of the valid categories below
  date:        string,            // ISO date string
}
```

`amount` must be stored as a `number`. Never store it as a string.

## Valid Categories

Categories are a hardcoded array defined in `src/App.jsx`:

```js
["food", "housing", "utilities", "transport", "entertainment", "salary", "other"]
```

Do not introduce new categories without updating this array.
