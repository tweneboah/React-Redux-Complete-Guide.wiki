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

# HOW TO MAKE A ROUTE PRIVATE

* Note that ```Route``` component from ```react-router-dom``` renders a component when a certain path is met
* Before the route can render the component, it needs the following props
1. exact
2. path
3. component: This is what it will render
* Instead of allowing the ```route``` to render a component when a certain path met we will create function/HOC that will render the component base on the props passed in to the hoc/private route we are going to create there we can make a decision whether that component should be rendered or not

### Normal route
```js
<Route exact path="/create" component={AddTodoPage} />
```
* Note in react anytime we call a component like this ```<AddTodoPage/>``` it means we are executing the component which is a function so anything we pass between the closing tag ```<<AddTodoPage ......./> becomes a prop to the component ```<AddTodoPage/>```

* When you ```console.log(props)``` you could see that the ```<Route />``` which is HOC has injected some props to ```<AddTodoPage/>```

## Creating a ```privateRoute/HOC``` and this component will return a ```Route```

# PrivateRoute

```js

const PrivateRoute = ({ isAuthenticated, component: Component, ...rest }) => {

//Calling this PrivateRoute  <PrivateRoute exact path="/create" component={AddTodoPage} />
//You could see that we pass in exact, path, component we have to destructure it like above
//The component passed in is what this function will render but since component are wriiten with UpperCase letter, we have to rename it as ```component: Component```
//Now to determine whether this function should render the component passed in we have check our redux store if a user is authenticated therefore we have to connect to redux and pass the state as props to this component and we will use that make decision 
//You could see that we used ```...rest``` this means we are taking all the props passed into this ``` <PrivateRoute exact path="/create" component={AddTodoPage} />```` because we only destructured ```component: Component``` from it


  return (
//Inside here, is what we will return a route and the require props for ```Route``` to render are
//1. exact 2. path 3. component. So we will we have to spread all these props to this Route and for the ```component``` we will decide if it should render  ```<Component />``` like so. And that's it !!!!!!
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