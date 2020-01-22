```js
import React from "react";
import { Route, Redirect } from "react-router-dom";
import LoginForm from "./LoginForm";
import { connect } from "react-redux";

const PrivateRoute = ({ isAuthenticated, component: Component, ...rest }) => {
  console.log("From private Route");

  return (
    <Route
      {...rest}
      component={() => {
        if (isAuthenticated) {
          return <Component />;
        } else {
          alert("Login before");
          return <Redirect to="/" />;
        }
      }}
    />
  );
};

const mapStateToProps = (state) => {
  return {
    isAuthenticated: !!state.auth.uid
  };
};

export default connect(mapStateToProps)(PrivateRoute);

```

# The logic behind how to make a route private

* First let's talk about a High Order Component (HOC)
* This is a normal function that takes another Component as an argument and it will return an enhanced Component
* The type of Component it will accept is what it will return

```js
const superMan = supermanCreator(IwantToBeSuperManOrMore)

superMan = The enhancedComponent
supermanCreator = The function that gives more power to IwantToBeSuperManOrMore / Original Component
IwantToBeSuperManOrMore = The component that want to be a superman
```

# Code example to demonstrate the use of HOC to make a component resuable

* In the app we are going build is a simple react app that display a count
* We want to display the current state when a user clicks on button again we also want to display the current state when a user hover on a text
* In this case we will need the following components

1. ButtonClickCounter
2. HoverTextCounter
3. App Component

* This means we will create individual function and state inside the two components

# ButtonClickCounter

```js
import React, { Component } from "react";


class ButtonClickCounter extends Component {

      this.state = {
        count: 0
      };
  

    handleCount = () => {
      this.setState((prevCount) => {
        return {
          count: prev.count + 1
        };
      });
    };

  render() {
    console.log(this.props);

    return (
      <div>
      
        <button onClick={this.handleCount}>
          Click X {this.count} times
        </button>
      </div>
    );
  }
}

export default ButtonClickCounter

```


# HoverTextCounter

```js
import React, { Component } from "react";


class HoverTextCounter extends Component {

      this.state = {
        count: 0
      };
  

    handleCount = () => {
      this.setState((prevCount) => {
        return {
          count: prev.count + 1
        };
      });
    };

  render() {
    console.log(this.props);

    return (
      <div>
      
        <button onClick={this.handleCount}>
          Click X {this.count} times
        </button>
      </div>
    );
  }
}

export default HoverTextCounter

```

# App.js

```js

function App() {
  return (
    <div className="App">
     <HoverCounter />
      <ClickCounter />
    
    </div>
  );
}
```

## You could see that we are repeating code that's where HOC Comes in

# Using HOC

* We will define all the functions that will be used by any component that requires the functions and then we will pass it as props to any component that will pass through this HOC

* The main concept is we will create function that accepts component thus either ```HoverTextCounter``` or  ```ButtonClickCounter```

* This HOC will return a modified component 

```js

const upDatedComponet = (OriginalComponent) => {
  class NewComponent extends Component {
    constructor(props) {
      super(props);

      this.state = {
        count: 0
      };
    }

    handleCount = () => {
      this.setState((prev) => {
        return {
          count: prev.count + 1
        };
      });
    };

    render() {
      return (
        <OriginalComponent
          name="Emma"
          handleCount={this.handleCount}
          count={this.state.count}
        />
      );
    }
  }
  return NewComponent;
};

export default upDatedComponet;

```

# Passing components to HOC

```js
class HoverTextCounter extends Component {
  render() {
    console.log(this.props);

    return (
      <div>
        <h1 onMouseOver={this.props.handleCount}>
          Hover {this.props.count} times
        </h1>
      </div>
    );
  }
}

export default upDatedComponet(HoverTextCounter);

```
