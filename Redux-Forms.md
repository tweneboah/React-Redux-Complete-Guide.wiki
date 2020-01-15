Redux form comes with action onChange, onSubmit

We get a lot of props validation, 
props: dirty/pristine

redux form is a high order component so we will pass our event form as parameter to redux form

Since we have redux formreducer we have to pass our eventForm and  our redux form to connect()
The arrangement is ReduxForm will take our EventForm Component as a parameter and the we connect the ReduxForm to connect Function. 

Remember the ReduxForm takes in a parameter that's the form name

```js

export default connect(
  mapStateToProps,
  actions
)(reduxForm({ form: "eventForm" })(EventForm));
```

# Field


* The Field component is how you connect each individual input to the Redux store. There are three fundamental things that you need to understand in order to use Field correctly:

* The name prop is required. It is a string path, in dot-and-bracket notation, corresponding to a value in the form values. 

* The component prop is required. It may be a Component, a stateless function, or a string name of one of the default supported DOM inputs (input, textarea or select) 

```js
 <Field name="title" component="input" placeholder="Event Title" /> : This will render input type
```

# CREATE RE-USABLE COMPONENT

The component prop is what it's rendered as input, select, textarea so we can create our own custom component to render

```js
/** @format */

import React from "react";
import { Form, Label } from "semantic-ui-react";

//Since this componet will render by redux Form Field it injects a lot of props so we will destructure it

//The input prop has many property like onChange, onBlur so we have to spread to the input field
const TextInput = ({
  input,
  width,
  type,
  placeholder,
  meta: { touched, error }
}) => {
  return (
    //The error prop is from semantic ui. !!error means boolean

    //We are returning semantic ui form field
    <Form.Field error={error && !!error}>
      {/* Input field */}
      <input {...input} placeholder={placeholder} type={type} />
      {touched && error && <Label basic="red">{error}</Label>}
    </Form.Field>
  );
};

export default TextInput;

```

# USING THE INPUT FIELD COMPONENT

```js

/** @format */

import React, { Component } from "react";
import { Segment, Form, Button } from "semantic-ui-react";
import { connect } from "react-redux";

import { reduxForm, Field } from "redux-form";
import TextInput from "../../../app/common/form/TextInput";

class EventForm extends Component {
    return (
      <Segment>
        <Form onSubmit={this.handleSubmit}>
          <Field name="title" component={TextInput} placeholder="Event Title" />
          <Field name="city" component={TextInput} placeholder="Event City" />
          <Field name="venue" component={TextInput} placeholder="Event Venue" />
          <Field name="date" component={TextInput} placeholder="Event Date" />
          <Button positive type="submit">
            Submit
          </Button>
          <Button type="button" onClick={this.props.history.goBack}>
            cancel
          </Button>
        </Form>
      </Segment>
    );
  }
}

//------------MAP STATE TO PROPS-------
const mapStateToProps = (state, ownProps) => {
return state
};

const actions = {
  createEvent,
  updateEvent
};

export default connect(
  mapStateToProps,
  actions
)(reduxForm({ form: "eventForm" })(EventForm));

```

# ReduxForm Props

### initial values

* We have to pass intialvalues to the reduxForm

The values with which to initialize your form in componentWillMount(). The values should be in the form { field1: 'value1', field2: 'value2' }. 

# handleSubmit


handleSubmit(eventOrSubmit) : Function
A function meant to be passed to <form onSubmit={handleSubmit}> or to <button onClick={handleSubmit}>. It will run validation, both sync and async, and, if the form is valid, it will call this.props.onSubmit(data) with the contents of the form data.

Optionally, you may also pass your onSubmit function to handleSubmit which will take the place of the onSubmit prop. For example: <form onSubmit={handleSubmit(this.save.bind(this))}>

If your onSubmit function returns a promise, the submitting property will be set to true until the promise has been resolved or rejected. If it is rejected with an object like new SubmissionError({ field1: 'error', field2: 'error' }) then the submission errors will be added to each field (to the error prop) just like async validation errors are. If there is an error that is not specific to any field, but applicable to the entire form, you may pass that as if it were the error for a field called _error, and it will be given as the error prop.

#### We have to pass our custom onFormSubmit to handleSubmit prop from redux

# our custom formSuubmit
```js
  onFormSubmit = (values) => {
    console.log(values);
  };

```

## passing it to redux handleSubmit

```js

 <Form onSubmit={this.props.handleSubmit(this.onFormSubmit)}>
```