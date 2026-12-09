# Ex.No:06 JavaScript Calculator
## Date:09-12-2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
```
Home (1).html

<html>
<head>
    <title>Calculator</title>
    <script src="Home.js"></script>
    <link href="Home (1).css" rel="stylesheet">
</head>
<body>
    <h1>THILLACK R</h1> 
    <h2>Ref no:26003316</h2>
    <div class="calculator">
        <input type="text" id="t1" disabled>
        <br><br>
        <button onclick="AppendNumber('1')">1</button>
        <button onclick="AppendNumber('2')">2</button>
        <button onclick="AppendNumber('3')">3</button>
        <button onclick="AC()">AC</button>
        <br><br>
        <button onclick="AppendNumber('4')">4</button>
        <button onclick="AppendNumber('5')">5</button>
        <button onclick="AppendNumber('6')">6</button>
        <button onclick="AppendOperator('*')">X</button>
        <br><br>
        <button onclick="AppendNumber('7')">7</button>
        <button onclick="AppendNumber('8')">8</button>
        <button onclick="AppendNumber('9')">9</button>
        <button onclick="AppendOperator('/')">/</button>
        <br><br>
        <button onclick="AppendNumber('0')">0</button>
        <button onclick="AppendOperator('+')">+</button>
        <button onclick="AppendOperator('-')">-</button>
        <button onclick="result()">=</button>
    </div>
</body>
</html>

Home (1).css

body
{
    margin: 0;
    height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    background-color: rgb(38, 255, 0);;
}
.calculator
{
    border: solid rgb(0, 183, 255);
    border-width: 10px;
    border-radius: 25px;
    padding: 35px;
    width: 220px;
    text-align: center;
    background-color: rgb(105, 13, 242);
}
input
{
    width: 210px;
    height: 40px;
    font-size: 22px;
    text-align: right;
    border-radius: 8px;
    border: none;
    background-color: white;
}
button
{
    width: 45px;
    height: 40px;
    border-radius: 10px;
    background-color: rgb(8, 233, 222);
    color: rgb(245, 7, 7);
    border: none;
    font-size: 16px;
}
button:hover
{
    background-color: rgb(212, 13, 47) ;
}

Home.js

function AppendNumber(x)
{
    document.getElementById('t1').value+=x;
}
function AppendOperator(y)
{
    document.getElementById('t1').value+=y;
}
function AC()
{
    document.getElementById('t1').value="";
}
function result()
{
    var expr=document.getElementById('t1').value;
    document.getElementById('t1').value=eval(expr);
}

```
## OUTPUT

![alt text](<calc/calcapp/static/Screenshot 2026-12-10 025954.png>)
![alt text](<calc/calcapp/static/Screenshot 2026-12-10 030015.png>)
## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
