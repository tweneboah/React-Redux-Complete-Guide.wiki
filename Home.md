# React Quick Guide
***

# React Forms - use v1-forms Repo

## Forms with only a single input

```javascript
import React, { Component } from 'react';

class Forms extends Component {

    state = {
        username: ''
    }

    handleSubmit = (e) => {
        e.preventDefault()
         console.log(this.state)
    }

    onhandleChangeUsername = (e) => {
        this.setState({
           username: e.target.value
        })
    }
    render() { 
        return ( 
            <div>
                <h1>Forms with Single Input</h1>
                <form onSubmit = {this.handleSubmit}>
                    <input type = 'text' value = {this.state.username} 
                      onChange = {this.onhandleChangeUsername}
                      placeholder= 'Username'
                    />
                    <button type='submit' >Submit</button>
                </form>
            </div>
         );
    }
}
 
export default Forms;
```

# Form with multiple inputs

```javascript
import React, { Component } from 'react';

class Forms extends Component {

    state = {
        username: '',
        lastname: '',
        firstname: ''
    }


    //For multiple input fields to avoid duplication of formChange handlers we use one onChange handler
    //This is how we do it
    //We will create only function
    //The name attribute of the form must be the same as the state variables

    //HANDLE CHANGE METHOD
    handleChange  = (e) => {
        this.setState({
            [e.target.name]:  e.target.value
        })

        //[e.target.name] can be equall username or lastname or firstname which is equall to the state values
    }

    //Handle Submit
    handleSubmit = (e) => {
        e.preventDefault()
         console.log(this.state)
         //We can make http request here
    }

//htmFor attribute

//This is for user friendly handling; thus when a user clicks on the text it jumps to it input field

//The htmlFor attribute must be the same as the id value given to the input field

    render() { 
        return ( 
            <div>
                <h1>Forms with Multiple Input</h1>
                <form onSubmit = {this.handleSubmit}>
                    
                    <label htmlFor = 'username'>Username</label>
                    <input type = 'text' value = {this.state.username} 
                      onChange = {this.handleChange}
                      placeholder= 'username'
                      name = 'username'
                      id='username'
                    />

                    <label htmlFor='lastname'>Lastname</label>
                    <input type = 'text' value = {this.state.lastname} 
                      onChange = {this.handleChange}
                      placeholder= 'Lastname'
                      name = 'lastname'
                      id = 'lastname'
                    />

                     <label htmlFor='firstname'>Firstname</label>
                     <input type = 'text' value = {this.state.firstname} 
                      onChange = {this.handleChange}
                      placeholder= 'Firstname'
                      name = 'firstname'
                      id = 'firstname'
                    />

                    <button type='submit' >Submit</button>
                </form>
            </div>
         );
    }
}
 
export default Forms;
```

## HandleSubmit() function explains

The handleFormSubmit() method takes care of making AJAX requests to the server. The data that needs to be sent is available at this.state.newUser. There are many libraries that you can use to make AJAX calls. I am going to use fetch here.


```javascript
handleFormSubmit(e) {
    e.preventDefault();
    let userData = this.state.newUser;

    fetch('http://example.com',{
        method: "POST",
        body: JSON.stringify(userData),
        headers: {
          'Accept': 'application/json',
          'Content-Type': 'application/json'
        },
      }).then(response => {
        response.json().then(data =>{
          console.log("Successful" + data);
        })
    })
  
```


```javascript
//Register a user

export const register = ({name, email, password}) => async dispatch => {
   const config  = {
       headers: {
           'Content-Type': 'application/json'
       }
   }

   const body = JSON.stringify({name, email, password})

   try {
       const res = await axios.post('/api/auth/register', body, config)

       //If everything was ok, then we dispatch register success
       dispatch({
           type: REGISTER_SUCCESS,
           payload: res.data //All what is coming from this route is a token
       })
        dispatch(loadUser())
        //Loading the user after registration

        
   } catch (err) {
 
    //Using the error action creator
    //These are the errors we defined inside our express routes under register pos
    //If there are erros then we give it setAlert action creator
    //We defined msg to store all errors in our backend
    console.log(err)
    const errors = err.response.data.errors;

    if(errors) {
        errors.forEach(error => dispatch(setAlert(error.msg, 'danger')))
    }
       dispatch({
           type: REGISTER_FAIL
       })
   }
}
```
