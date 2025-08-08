# Basic Calculator Program

## 📌 Objective
The purpose of this program is to **practice creating Python programs** that:
- Perform **arithmetic operations**.
- Handle **user input**.
- Work with **variables and data types**.
- Produce clear, formatted **output**.

This project is part of an assignment to help learners understand basic Python concepts.

---

## 📖 Description
The **Basic Calculator Program** is a simple Python script that:
1. **Asks the user** to input two numbers.
2. **Asks the user** to choose a mathematical operation (`+`, `-`, `*`, `/`).
3. **Performs** the chosen operation.
4. **Displays** the full calculation and result in a clear format.

It also includes:
- **Error handling** for invalid operations.
- **Prevention of division by zero** errors.

---

## ⚙️ How It Works
1. **Input Stage**
   - The user is prompted to enter:
     - First number.
     - Second number.
     - Desired operation (`+` for addition, `-` for subtraction, `*` for multiplication, `/` for division).
   - Numbers are stored as **floating-point values** to allow decimal inputs.

2. **Processing Stage**
   - The program checks the chosen operation using `if...elif...else` statements.
   - Performs the calculation using Python’s arithmetic operators.
   - Handles division by zero by showing an error message instead of crashing.

3. **Output Stage**
   - Displays the calculation in the format:
     ```
     10 + 5 = 15
     ```
   - If the operation is invalid, displays:
     ```
     Invalid operation! Please enter +, -, * or /.
     ```

---

## 🖥️ Example Run

### Example 1: Addition
