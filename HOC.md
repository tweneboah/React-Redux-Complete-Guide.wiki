```js
/** @format */

import React, { Component } from "react";

//Sharing common functions to component
//Reuse code
//A function takes a component as an argument and returns a new component
//HOC add additional functionalities to original component
//The new component can be refered as an enhanced component

// const superMan = supermanCreator(IwantToBeSuperManOrMore)

//Using the HOC export default upDatedComponet(HoverCounter);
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



```js
/** @format */

import React, { Component } from "react";
import upDatedComponet from "../WithCounter";

class ClickCounter extends Component {
  render() {
    console.log(this.props);

    return (
      <div>
        <h1>{this.props.name}</h1>
        <button onClick={this.props.handleCount}>
          Click X {this.props.count} times
        </button>
      </div>
    );
  }
}

export default upDatedComponet(ClickCounter);

```



```js
/** @format */

import React, { Component } from "react";
import upDatedComponet from "../WithCounter";

class HoverCounter extends Component {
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

export default upDatedComponet(HoverCounter);

```



```js
/** @format */

import React from "react";
import "./App.css";
import ClickCounter from "./components/ClickCounter";
import HoverCounter from "./components/HoverCounter";

function App() {
  return (
    <div className="App">
      <header className="App-header">
        <HoverCounter />
        <ClickCounter />
      </header>
    </div>
  );
}

export default App;

```