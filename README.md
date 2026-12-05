Ex04 – Simple Calculator using React.js.

Date: 05-12-2026
Name: Sifiz A
Reg No: 212225040414

AIM

To develop a Simple Calculator using React.js with a clean and responsive design, ensuring a smooth user experience across different screen sizes.

ALGORITHM

Step 1: Create a React application using the following commands:

npx create-react-app simple-calculator
cd simple-calculator
npm start

Step 2: Open the project in VS Code and navigate to the src folder.

Step 3: Create a new file named Calculator.js and define the basic calculator component.

Step 4: Design the calculator interface with a display screen and buttons for numbers (0–9), arithmetic operators (+, -, *, /), clear (C), and equal (=).

Step 5: Create a Calculator.css file and add the necessary CSS styles.

Step 6: Open App.js, import the Calculator component, and render it.

Step 7: Start the development server using npm start.

Step 8: Open http://localhost:3000/ in the browser.

Step 9: Test the calculator by entering numbers and performing arithmetic operations.

Step 10: Fix styling issues and refine the content placement.

Step 11: Deploy the website.

Step 12: Upload the project to GitHub for version control and sharing.

PROGRAM:

App.js
```

import React from 'react';
import Calculator from './Calculator';

function App() {
  return (
    <div>
      <Calculator />
    </div>
  );
}

export default App;


```
calculator.css
```

.calculator {
  width: 300px;
  margin: 50px auto;
  padding: 20px;
  background-color: #222;
  border-radius: 10px;
  text-align: center;
}

.calculator h2 {
  color: white;
}

.display {
  width: 90%;
  height: 45px;
  margin-bottom: 15px;
  font-size: 22px;
  text-align: right;
  padding: 5px;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

button {
  height: 50px;
  font-size: 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  background-color: #eee;
}

button:hover {
  background-color: #bbb;
}

.clear {
  background-color: orange;
}

.equal {
  background-color: lightgreen;
}

```
calculator.js
```

import React, { useState } from 'react';
import './Calculator.css';

function Calculator() {
  const [display, setDisplay] = useState('');

  const handleClick = (value) => {
    setDisplay(display + value);
  };

  const clearDisplay = () => {
    setDisplay('');
  };

  const calculate = () => {
    try {
      setDisplay(String(eval(display)));
    } catch {
      setDisplay('Error');
    }
  };

  return (
    <div className="calculator">
      <h2>Simple Calculator</h2>

      <input
        type="text"
        value={display}
        readOnly
        className="display"
      />

      <div className="buttons">
        <button onClick={clearDisplay} className="clear">C</button>
        <button onClick={() => handleClick('/')}>/</button>
        <button onClick={() => handleClick('*')}>*</button>
        <button onClick={() => handleClick('-')}>-</button>

        <button onClick={() => handleClick('7')}>7</button>
        <button onClick={() => handleClick('8')}>8</button>
        <button onClick={() => handleClick('9')}>9</button>
        <button onClick={() => handleClick('+')}>+</button>

        <button onClick={() => handleClick('4')}>4</button>
        <button onClick={() => handleClick('5')}>5</button>
        <button onClick={() => handleClick('6')}>6</button>
        <button onClick={() => handleClick('1')}>1</button>

        <button onClick={() => handleClick('2')}>2</button>
        <button onClick={() => handleClick('3')}>3</button>
        <button onClick={() => handleClick('0')}>0</button>
        <button onClick={calculate} className="equal">=</button>
      </div>
    </div>
  );
}

export default Calculator;

```
OUTPUT
![alt text](image1.png)
![alt text](image2.jpeg)

RESULT

The program for developing a Simple Calculator using React.js was executed successfully.
