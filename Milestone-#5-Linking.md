## Introduction
We are now very close to the final line. Your last task is to tie the calculations module with the components and to add the interaction to the buttons. If you remember how to pass event handlers as a props from Parent to Children components, you will complete this lesson faster than the speed of light!

## Requirements

1. **App** component
##### - The **App** component is going to be your stateful parent component. Initialize its state in the constructor with three properties: `total`, `next` and `operation`, just like in your `calculate.js` module. By default, they should all be set to `null`.
##### - Implement the `handleClick` function which takes `buttonName` as an argument and changes the state based on the result of the `calculate` function.
##### - Pass the `total` or `next` value to **Display** to display the current result.
##### - Pass `handleClick` as a `clickHandler` property to **ButtonPanel**

```js
./src/components/app.js

import React from 'react';
import Display from './Display';
import ButtonPanel from './ButtonPanel';
import calculate from '../logic/calculate'
import '../styles/styles.css';

export default class Application extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      total: null,
      next: null,
      operation: null
    };
    this.handleClick = this.handleClick.bind(this);
  }
  handleClick(buttonName) {
    this.setState(calculate(this.state, buttonName));
  }

  render() {
    let calc;
    const { next, total } = this.state;
    if (next !== null) {
      calc = next;
    } else if (total !== null) {
      calc = total;
    }
    return (
      <div className="app">
        <Display calc={calc} />
        <ButtonPanel clickHandler={this.handleClick} />
      </div>
    );
  }
}
```

2. **ButtonPanel**
##### - Implement the `handleClick` function which takes `buttonName` as an argument and returns `clickHandler` from props.
##### - Pass the `clickHandler` property to each button in the panel.

```js
./src/components/button.js

import React from 'react';
import PropTypes from 'prop-types';
import Button from './Button';

const ButtonPanel = ({ clickHandler }) => {
  const Gray = '#e0e0e0';
  return (
    <div className="buttonpanel">
      <div>
        <Button key="AC" name="AC" color={Gray} clickHandler={clickHandler} />
        <Button key="+/-" name="+/-" color={Gray} clickHandler={clickHandler} />
        <Button key="%" name="%" color={Gray} clickHandler={clickHandler} />
        <Button key="÷" name="÷" clickHandler={clickHandler} />
      </div>
      <div>
        <Button key="7" name="7" color={Gray} clickHandler={clickHandler} />
        <Button key="8" name="8" color={Gray} clickHandler={clickHandler} />
        <Button key="9" name="9" color={Gray} clickHandler={clickHandler} />
        <Button key="X" name="X" clickHandler={clickHandler} />
      </div>
      <div>
        <Button key="4" name="4" color={Gray} clickHandler={clickHandler} />
        <Button key="5" name="5" color={Gray} clickHandler={clickHandler} />
        <Button key="6" name="6" color={Gray} clickHandler={clickHandler} />
        <Button key="-" name="-" clickHandler={clickHandler} />
      </div>
      <div>
        <Button key="1" name="1" color={Gray} clickHandler={clickHandler} />
        <Button key="2" name="2" color={Gray} clickHandler={clickHandler} />
        <Button key="3" name="3" color={Gray} clickHandler={clickHandler} />
        <Button key="+" name="+" clickHandler={clickHandler} />
      </div>
      <div>
        <Button key="0" name="0" color={Gray} half clickHandler={clickHandler} />
        <Button key="." name="." color={Gray} clickHandler={clickHandler} />
        <Button key="=" name="=" clickHandler={clickHandler} />
      </div>
    </div>
  );
};

ButtonPanel.propTypes = {
  clickHandler: PropTypes.func.isRequired,
};

export default ButtonPanel;
```

3. **Button**
##### - Implement the `handleClick` function which takes `buttonName` as an argument and returns `clickHandler` from props.
##### - Use the `onClick` event to attach the `handleClick` event to the button.
##### - Documentation: https://reactjs.org/docs/events.html#mouse-events

```js
import React from 'react';
import PropTypes from 'prop-types';
import Button from './Button';

const ButtonPanel = ({ clickHandler }) => {
  const Gray = '#e0e0e0';
  return (
    <div className="buttonpanel">
      <div>
        <Button key="AC" name="AC" color={Gray} clickHandler={clickHandler} />
        <Button key="+/-" name="+/-" color={Gray} clickHandler={clickHandler} />
        <Button key="%" name="%" color={Gray} clickHandler={clickHandler} />
        <Button key="÷" name="÷" clickHandler={clickHandler} />
      </div>
      <div>
        <Button key="7" name="7" color={Gray} clickHandler={clickHandler} />
        <Button key="8" name="8" color={Gray} clickHandler={clickHandler} />
        <Button key="9" name="9" color={Gray} clickHandler={clickHandler} />
        <Button key="X" name="X" clickHandler={clickHandler} />
      </div>
      <div>
        <Button key="4" name="4" color={Gray} clickHandler={clickHandler} />
        <Button key="5" name="5" color={Gray} clickHandler={clickHandler} />
        <Button key="6" name="6" color={Gray} clickHandler={clickHandler} />
        <Button key="-" name="-" clickHandler={clickHandler} />
      </div>
      <div>
        <Button key="1" name="1" color={Gray} clickHandler={clickHandler} />
        <Button key="2" name="2" color={Gray} clickHandler={clickHandler} />
        <Button key="3" name="3" color={Gray} clickHandler={clickHandler} />
        <Button key="+" name="+" clickHandler={clickHandler} />
      </div>
      <div>
        <Button key="0" name="0" color={Gray} half clickHandler={clickHandler} />
        <Button key="." name="." color={Gray} clickHandler={clickHandler} />
        <Button key="=" name="=" clickHandler={clickHandler} />
      </div>
    </div>
  );
};

ButtonPanel.propTypes = {
  clickHandler: PropTypes.func.isRequired,
};

export default ButtonPanel;

```

#### Add display conditions

```js
./src/logic/calculate.js

import operate from './operate';

const calculate = (props, buttonName) => {
  let { total, next, operation } = props;
  const operands = ['+', 'X', '-', '÷'];
  const nums = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9'];
  if (buttonName === 'AC') {
    [total, next, operation] = [null, null, null];
  }
  if (buttonName === '+/-') {
    if (total) (total *= -1);
    if (next) (next *= -1);
    operation = null;
  }
  if (buttonName === '%') {
    if (total) next = (0.01 * total);
  }
  if (buttonName === '=') {
    if (total && next && operation) {
      total = operate(total, next, operation);
      next = null;
      operation = null;
    }
  }
  if (operands.includes(buttonName)) {
    if (total) operation = buttonName;
  } else if (operation && nums.includes(buttonName)) {
    next = next ? next + buttonName : buttonName;
  } else if (nums.includes(buttonName)) {
    total = total ? total + buttonName : buttonName;
  } else if (!next && !operation && buttonName === '.') {
    total = total.includes(buttonName) ? total : total + buttonName;
  } else if (total && operation && buttonName === '.') {
    next = next.includes(buttonName) ? next : next + buttonName;
  }
  return { total, next, operation };
};

export default calculate;

```

#### Stringify operands

```js
import Big from 'big-js';

const operate = (numberOne, numberTwo, operation) => {
  const [one, two] = [Big(numberOne), Big(numberTwo)];
  switch (operation) {
    case '+':
      return one.plus(two).toString();
    case '-':
      return one.minus(two).toString();
    case 'X':
      return one.times(two).toString();
    case '÷':
      return one.div(two).toString();
    default:
      return '0';
  }
};

export default operate;
```

Source [here](https://github.com/microverseinc/project-react-calculator/blob/master/milestones/MILESTONE_5.md)