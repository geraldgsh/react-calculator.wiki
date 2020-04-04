## Introduction
Your basic project structure is all setup and working. Yay! Now, it is time to start with the real coding by defining the basic React components which will compose your whole calculator.

The calculator must have a root component called **App** which will contain a **Display** component responsible for
displaying the outcome of the calculations, and a **ButtonPanel** component which will just be a container for all the buttons. Finally each button in **ButtonPanel** will implement the **Button** component which represents a single button.

## Requirements

1. Prepare the directory structure
    - Create a `components` directory in the `src` folder.
    - Create four files in there, each one representing one React component. For instance, the 'App' component should be
     placed in 'src/components/App.js'.


```sh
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
    ├── components
        ├── App.js
        ├── Display.js
        ├── Button.js
        └── ButtonPanel
```

2. Implement the **App** component
    - **App** should implement the `render` function.
    - The `render` function should display **Display** and **ButtonPanel**.
    - **REMEMBER!** JSX will not compile unless your render function returns a single element. Wrap the children components with a div tag and give it an appropriate ID.

```js
./components/App.js

import React from 'react';
import Display from './Display';
import ButtonPanel from './ButtonPanel';

export default class Application extends React.Component {
  constructor(props) {
    super(props);
    this.state = {};
  }

  render() {
    return (
      <div className="app">
        <Display />
        <ButtonPanel />
      </div>
    );
  }
}
```

3. Implement the **Display** component
    - It should accept the result of the calculation as an incoming prop.
    - The result prop should be a String.
    - The default value of the result prop should be 0.

```js
import React from 'react';
import PropTypes from 'prop-types';

const Display = props => {
  const { result } = props;
  return (
    <div className="display">
      {result}
    </div>
  );
};

Display.prop = {
  result: PropTypes.string,
};

Display.defaultProps = {
  result: '0',
};

export default Display;
```

4. Implement the **Button** component
    - It should accept a button name as a prop.
    - The button name prop should be a String.

```
./components/button.js

import React from 'react';
import PropTypes from 'prop-types';

const Button = props => {
  const { name } = props;
  return (
    <button className="buttons" type="button">
      {name}
    </button>
  );
};
Button.propTypes = {
  name: PropTypes.string.isRequired,
};

export default Button;

```

5. Implement the **ButtonPanel** component
    - It should render the calculator panel with all the buttons in the following groups: (use divs to divide buttons into groups)
        - Group 1: AC, +/-, %, +
        - Group 2: 7, 8, 9, X
        - Group 3: 4, 5, 6, -
        - Group 4: 1, 2, 3, +
        - Group 5: 0, ., =

```js
./components/ButtonPanel.js

import React from 'react';
import Button from './Button';

const ButtonPanel = () => {
  return (
    <div className="buttonpanel">
      <div>
        <Button name="AC" />
        <Button name="+/-" />
        <Button name="%" />
        <Button name="÷" />
      </div>
      <div>
        <Button name="7" />
        <Button name="8" />
        <Button name="9" />
        <Button name="X" />
      </div>
      <div>
        <Button name="4" />
        <Button name="5" />
        <Button name="6" />
        <Button name="-" />
      </div>
      <div>
        <Button name="1" />
        <Button name="2" />
        <Button name="3" />
        <Button name="+" />
      </div>
      <div>
        <Button name="0" />
        <Button name="." />
        <Button name="=" />
      </div>
    </div>
  );
};

export default ButtonPanel;

```


If you fulfilled all requirements properly, you should see a pretty ugly page full of non-functional buttons. Don't worry, you will add some functionality in the next milestone!

Source [here](https://github.com/microverseinc/project-react-calculator/blob/master/milestones/MILESTONE_2.md#introduction).