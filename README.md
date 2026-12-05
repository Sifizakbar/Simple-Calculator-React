Ex04 Simple Calculator - React Project
Date:05-12-2026
Name : Sifiz A
Reg No : 212225040414
AIM
To develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

ALGORITHM
STEP 1
Create a React App.

STEP 2
Open a terminal and run:

npx create-react-app simple-calculator
cd simple-calculator
npm start
STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

STEP 5
Create a new file Calculator.css in src/ and add the styling.

STEP 6
Open src/App.js and modify it.

STEP 7
Start the development server. npm start

STEP 8
Open http://localhost:3000/ in the browser.

STEP 9
Test the calculator by entering numbers and operations.

STEP 10
Fix styling issues and refine content placement.

STEP 11
Deploy the website.

STEP 12
Upload to GitHub Pages for free hosting.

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
RESULT
The program for developing a simple calculator in React.js is executed successfully.