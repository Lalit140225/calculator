# calculator
# 🧮 Simple Calculator Function

This is a basic calculator function in Python that performs addition, subtraction, multiplication, and division based on the given operator.

## 🔧 Usage

```python
def calculator(a, b, operator):
    if operator == "+":
        print(a + b)
    elif operator == "-":
        print(a - b)
    elif operator == "*":
        print(a * b)
    else:
        print(a / b)

calculator(2, 14, '*')  # Output: 28

🚀 Features

➕ Addition

➖ Subtraction

✖️ Multiplication

➗ Division

⚠️ Notes

The function uses print to display the result.

Division by zero is not handled and will raise an error.

The operator should be one of: "+", "-", "*", or any other string for division.

📜 License

This code is free to use and modify! Have fun calculating! 🎉
