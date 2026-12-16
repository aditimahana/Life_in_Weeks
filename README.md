# Life in Weeks 🗓️

A beginner-friendly Python project from **Day 2 of Angela Yu's 100 Days of Code: The Complete Python Pro Bootcamp**.

## 📌 Overview

Life in Weeks is a simple Python program that calculates the estimated number of weeks remaining in a person's life, assuming a life expectancy of 90 years.

The program asks the user for their current age, calculates the number of years remaining until 90, converts those years into weeks, and displays the result.

This project introduces basic Python concepts while demonstrating how mathematical calculations can be incorporated into interactive programs.

## ⚙️ How It Works

The program follows three main steps:

1. **User Input:** Asks the user to enter their current age.
2. **Calculation:** Calculates the remaining years by subtracting their age from 90, then multiplies the result by 52 to estimate the remaining weeks.
3. **Output:** Displays the estimated number of weeks remaining.

### Example

```text
What is your current age? 13
You have 4004 weeks left.
```

## 💻 Concepts Practised

- **Variables:** Storing information such as the user's age, remaining years and remaining weeks.
- **User Input:** Using `input()` to collect information from the user.
- **Data Type Conversion:** Using `int()` to convert the input into an integer.
- **Functions:** Defining and calling a function using `def`.
- **Arithmetic Operations:** Using subtraction and multiplication to perform calculations.
- **F-Strings:** Formatting variables into readable output using f-strings.

## 🧮 Mathematical Logic

The program uses two simple calculations:

**Step 1: Calculate remaining years**

```python
years_left = 90 - age
```

**Step 2: Convert remaining years into weeks**

```python
weeks_left = years_left * 52
```

The calculation assumes:
- A life expectancy of 90 years.
- 52 weeks in each year.
- The calculation is an estimate rather than an exact prediction.

## 🚀 Running the Program

1. Make sure Python is installed on your computer.
2. Clone or download this repository.
3. Open the project in your preferred Python IDE.
4. Run the Python file.
5. Enter your current age when prompted.

## 🌱 Future Improvements

Potential improvements for this project include:
- Allowing users to customise their target life expectancy.
- Displaying the remaining days, months and years.
- Adding input validation to prevent invalid age entries.
- Handling ages above the assumed life expectancy.

## 📚 Learning Source

Angela Yu's **100 Days of Code: The Complete Python Pro Bootcamp**.

This project was completed as part of my journey towards developing foundational Python programming skills.
