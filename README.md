# Calculator
Ex.No:06 JavaScript Calculator
Date:1/12/2026


AIM
To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

ALGORITHM
Create an HTML page to design the calculator interface.
Create a display field to show the numbers and calculation results.
Create buttons for digits from 0 to 9 and arithmetic operators.
Use CSS to arrange and style the calculator buttons and display.
Write JavaScript functions to handle button clicks.
Store the entered numbers and operators in the calculator display.
Use JavaScript to evaluate the arithmetic expression.
Display the calculated result on the calculator screen.
Provide a clear button to reset the calculator.
Test the calculator with different arithmetic operations.
PROGRAM
```
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculator</title>

    <link rel="stylesheet" href="{% static 'style.css' %}">
    <script src="{% static 'script.js' %}" defer></script>
</head>
<body>

    <div class="calculator-container">

        <div class="calculator">

            <div class="calculator-header">
                <h1>Calculator</h1>
                <p>Simple & Smart Calculation</p>
            </div>

            <input type="text" id="display" value="0" readonly>

            <div class="buttons">

                <button class="clear" data-action="clear">AC</button>
                <button class="delete" data-action="delete">DEL</button>
                <button class="operator" data-action="percent">%</button>
                <button class="operator" data-value="/">÷</button>

                <button data-value="7">7</button>
                <button data-value="8">8</button>
                <button data-value="9">9</button>
                <button class="operator" data-value="*">×</button>

                <button data-value="4">4</button>
                <button data-value="5">5</button>
                <button data-value="6">6</button>
                <button class="operator" data-value="-">−</button>

                <button data-value="1">1</button>
                <button data-value="2">2</button>
                <button data-value="3">3</button>
                <button class="operator" data-value="+">+</button>

                <button data-action="decimal">.</button>
                <button data-value="0">0</button>
                <button class="operator equal" data-action="calculate">=</button>

            </div>

            <div class="footer">
                POWERED BY JAVASCRIPT
            </div>

        </div>

    </div>

</body>
</html>
```



OUTPUT

<img width="1328" height="806" alt="Screenshot 2026-12-08 103758" src="https://github.com/user-attachments/assets/b9d43e1f-edf2-4fb0-929b-3c6f0870489d" />



RESULT
Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

