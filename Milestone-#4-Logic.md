## Introduction
Let's put aside the React work for a moment. We will now focus on the heart of the calculator, its logic. In this milestone we will implement two JavaScript modules: `calculate.js` and `operate.js` which will be responsible for all calculations. Finally, we will include those modules in the **App** component so we can hook them up to other components in the next milestone.

## Requirements

1. Preparation
##### - Create a new `logic` folder inside `src` and initialize two javascript files there: `calculate.js` and `operate.js`.
##### - Add the [big.js](https://github.com/MikeMcl/big.js/) package to your project dependencies.

```
react-calculator
├── README.md
├── node_modules
├── package.json
├── .gitignore
├── public
│   ├── favicon.ico
│   ├── index.html
│   └── manifest.json
└── src
    ├── index.js
    ├── index.css
    ├── components
        ├── App.js
        ├── Button.js
        ├── ButtonPanel.js
        └── DIsplay.js
    ├── styles
        └── styles.css
    ├── logic
        ├── calculate.js
        └── operate.js
```

```
$ npm install big.js

+ big.js@5.2.2
removed 7 packages, updated 1 package and audited 1279335 packages in 12.308s

60 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

2. Implement the `calculate.js` module
##### - It should contain one default method: `calculate`.
##### - The `calculate` method should accept a calculator data object and a button name as arguments.
##### - The calculator data object should contain three properties: `total`, `next` and `operation`.
##### - This method should use the buttonName argument to mutate the calculator's data object and return its modified version. For instance if `buttonName == "+/-"`, it should multiply `total` and `next` by `-1` to make it negative or positive.

```js
./src/components/calculate.js

import operate from './operate';

const calculate = (props, buttonName) => {
  let { total, next, operation } = props;
  if (buttonName === 'A/C') {
    total = null;
    next = null;
    operation = null;
  }
  if (buttonName === '+/-') {
    if (total) total *= -1;
    if (next) next *= -1;
  }
  if (buttonName === '%') {
    if (total) next = 0.01 * total;
  }
  if (buttonName === '=') {
    if (total && next) {
      total = operate(total, next, operation);
      next = null;
      operation = null;
    }
  }
  if (['+', '-', 'x', '÷', '%'].includes(buttonName)) {
    operation = buttonName;
  } else if (operation) {
    total += buttonName;
  } else {
    next += buttonName;
  }
  return { total, next, operation };
};

export default calculate;
```

3. Implement the `operate.js` module
##### - It should import the `big.js` module from the corresponding npm package.
##### - It should implement one default function named `operate`.
##### - The `operate` function should accept `numberOne`, `numberTwo` and `operation` as arguments.
##### - Using the value of the `operation` argument, this method should perform a simple math operation. For instance if `operation == "-"`, it should return the result of subtracting the two passed numbers. Remember to wrap the numbers with `big.js` classes so you can operate on big numbers.
##### - If the `buttonName` in `calculate.js` is equal to any operation (e.g. +, -, x, ÷, %), `operate.js` should be used to calculate the `total` property.

```js
./src/components/operate.js

import Big from 'big-js';

const operate = (numberOne, numberTwo, operation) => {
  const [one, two] = [Big(numberOne), Big(numberTwo)];
  switch (operation) {
    case '+':
      return one.plus(two);
    case '-':
      return one.minus(two);
    case 'x':
      return one.times(two);
    case '/':
      return one.div(two);
    default:
      return '0';
  }
};

export default operate;
```

4. Add `calculate.js` to the **App** component
##### - Import the `calculate` function.

```js
./src/components/calculate.js

import operate from './operate';
```