# BMI Calculator (Python)

## 📌 Project Description
This is a simple Python command-line application that calculates the Body Mass Index (BMI) based on the user's weight and height. It also classifies the BMI into standard health categories.

## ✨ Features
- Accepts user weight in kilograms (kg)
- Accepts user height in meters (m)
- Calculates BMI using the standard formula
- Displays BMI rounded to two decimal places
- Classifies BMI as:
  - Underweight
  - Normal
  - Overweight
  - Obese
- Handles invalid and non-numeric inputs

## 🛠️ Technologies Used
- Python 3

## 📂 Project Structure
```
BMI-Calculator/
│── bmi_calculator.py
│── README.md
```

## ▶️ How to Run

1. Make sure Python 3 is installed.
2. Download or clone the project.
3. Open a terminal in the project folder.
4. Run the program:

```bash
python bmi_calculator.py
```

## 💻 Example Output

```
===== BMI Calculator =====
Enter your weight (kg): 70
Enter your height (m): 1.75

===== BMI Result =====
Your BMI: 22.86
Category: Normal
```

## 🧮 BMI Formula

```
BMI = Weight (kg) / Height² (m²)
```

## 📊 BMI Categories

| BMI Range | Category |
|-----------|----------|
| Below 18.5 | Underweight |
| 18.5 – 24.9 | Normal |
| 25.0 – 29.9 | Overweight |
| 30.0 and above | Obese |

## ✅ Error Handling
- Prevents zero or negative values.
- Handles non-numeric input using exception handling.

## 🎯 Learning Outcomes
- User input with `input()`
- Type conversion using `float()`
- Conditional statements (`if-elif-else`)
- Exception handling with `try-except`
- Mathematical calculations
- Output formatting

# 🔐 Password Generator (Python)

A simple and secure Password Generator built with Python. This command-line application allows users to generate strong random passwords based on their preferences.

## 📌 Features

- Generate random passwords
- Custom password length (minimum 8 characters)
- Choose from:
  - Uppercase letters (A-Z)
  - Lowercase letters (a-z)
  - Numbers (0-9)
  - Special symbols (!, @, #, etc.)
- Input validation for password length
- Requires at least two character types for better security
- Option to generate multiple passwords

## 🛠️ Technologies Used

- Python 3
- `random` module
- `string` module

## 📂 Project Structure

```
Password-Generator/
│── password_generator.py
│── README.md
```

## ▶️ How to Run

1. Make sure Python 3 is installed.
2. Download or clone this repository.
3. Open a terminal in the project folder.
4. Run the program:

```bash
python password_generator.py
```

## 💻 Sample Output

```
Enter password length (minimum 8): 12
Include uppercase letters? (y/n): y
Include lowercase letters? (y/n): y
Include numbers? (y/n): y
Include symbols? (y/n): y

Generated Password:
A@8kP!2mQ#7x
```

## ✅ Validation

- Password length must be at least 8 characters.
- At least two character types must be selected.
- Invalid inputs are handled using exception handling.

## 📚 Concepts Used

- Functions
- Loops
- Conditional Statements
- Exception Handling
- Strings
- Randomization

## 👨‍💻 Author
**Shaik Fazal**
