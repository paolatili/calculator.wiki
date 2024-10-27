## 1. Project Overview

* Title: Calculator
* Description: A web-based calculator app developed with JavaScript ECMAScript 6, HTML, and CSS that performs a couple of arithmetic and trigonometric operations.
* Purpose: This app allows users to perform calculations like addition, subtraction, multiplication, division, square root, trigonometric calculations etc, in a straightforward and user-friendly interface.
* Live preview: You can have a live preview of this project in: https://paolatili.github.io/calculator

## 2.	Technologies Used

* JavaScript: Provides the interactive functionality.
* HTML: Structure and layout.
* CSS: Styling and design.


## 3.	 Features

* Simple UI, responsive to fit different screen sizes, with easy-to-read buttons, nice display and alerts.
* The UI comes in two modes: dark and light mode to fit users’ preferences.
* Supports:
  * Basic operations: addition, subtraction, multiplication, division.
  * More advanced operations like sin, cos, tan, square root, percentage, logarithm (base 10) and square.
  * Clear (C) – deletes last character. If equal is clicked, it deletes the output and returns the focus to the imputed equation. Each character added (operator or number) is inserted after the last character added before pressing equal. 
  * All Clear (AC) – deletes all characters inserted and displays 0 on the screen.
  * RAD | DEG button – to switch the measurement unit of angles. So, if RAD is selected, all trigonometric calculations will be on radians, and vice-versa.
  * Brackets are also allowed to change the order of operations’ execution.
* Responsive design for compatibility with different screen sizes.
* Supports keyboard inputs for characters and operations.
* Error handling for invalid input. Alerts will be generated on top right of the screen.

## 4.	Getting Started

* Installation:
  * Clone or download the repository.
    * To clone the repository check[: How to clone a repository in GitHub](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) 
    * To download this repository click on <> Code  and then “Download ZIP folder”. After downloading, unzip it.
  * Open calculator.html in a web browser to start the app.
* Prerequisites: Basic knowledge of HTML, CSS, and JavaScript.
* GitHub link: https://github.com/paolatili/calculator 

## 5.	Code Structure

The project is structured as follows:

It contains three folders: 

* Scripts – where the main logic is placed. This folder contains the main calculator.js file where the main functions are implemented. It handles the calculator logic, including button click events, calculations, and error handling. and a utils.js file located in helpers folder that contains additional functions used to perform calculations.
* Styles – this folder contains the styling located in style.css file which defines the styles, including button colors, text alignment, and layout.
* Icons – Where svg icons are located.

And one HTML file: calculator.html: Contains the calculator layout, including buttons and display screen.

## 6.	JavaScript Functions

This section outlines key JavaScript functions used in the calculator app, that are called after a character or operation is clicked:

* **inputCharacter(character):** It’s the main function that handles characters clicked on the calculator’s keyboard. It has three main functions: to check if the character is number, operator or bracket, check if this character is allowed (for example the insertion of multiple operators isn’t allowed) and to insert it to the screen.
* **calcResult():** This function is triggered when “=” is clicked. It evaluates the value of the expression inserted using eval() function after the string is restructured and checked if ready to be evaluated. (It handles error cases like clicking equal after an operator or when brackets aren’t balanced).
* **eraseAll():** Is triggered when “AC” button is clicked and erases all data from screen, setting dhe result and the displayed text to 0.
* **eraseLastCharacter():** Is triggered when “C” is clicked and erases the last character inputed. It’s function is to revert the operation - It handles cases of erasing after clicking “=” which send the focus back to the expression.
* **calculateTrigExpression(expression):** Is triggered when sin,cos or tan is clicked and holds the logic to perform the trigonometric calculation on the last inserted number only. So, calculation of trigonometric value of an expression is not supported. Also it doesn’t work after clicking equal.
* **advancedOperations(‘operation’, ‘type’):** Is triggered when log10 or square root is clicked and contains the logic to only allow this operation on positive numbers. It performs the calculations on the last inserted numbers only.
* **calculateSquarePower():** Calculates the power of the last inserted number.
* **calculatePercentage()**: Calculates the percentage of the last inserted number.
* **calculateInDegree():** Triggered when RAD | DEG button is clicked and is used to change the unit of calculation.
* **changeTheme()**: Is triggered when the button on the top-left is clicked to change the theme from dark mode to light mode and vice-versa. This function firstly check if there’s any previous preference on themes (saved on localhost) and if not then by defalut it shows light mode. If the button is clicked, the mode is switched.

 Note: Inline comments in calculator.js provide further explanation within each function.

## 7.	Known Issues and Limitations

* Does not support calculations of advanced operations after clicking “=”.
* Limited precision for long decimal calculations.
* Does not support calculations on negative numbers -> every advanced operation is performed on the last inputed value: So if - and then 9 is inputed, and then x^2 is pressed, the result will be - 81 -> operation only on the last inputed value.


## 8.	Further improvements

* Implement memory functions (M+, M-, MR).
* Implement sign changing of numbers.
* Implement X^a , logx and other advanced calculations.
* Improve calculation of advanced operations to allow them operate in a full expression rather than just the last inserted number.
* Add a history feature for tracking previous calculations.
