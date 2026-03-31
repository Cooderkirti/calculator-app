ops.includes(value) && calc === ''
👉 Means:
    1. User clicked an operator
    2. AND calculator is empty

ops.includes(value) && ops.includes(calc.slice(-1))

Let’s break this:
  1. calc.slice(-1) → last character
  2. ops.includes(calc.slice(-1)) → last thing is operator

🔍 What does eval(calc + value) do?
It converts math string → real math.
eval("12+3") → 15

