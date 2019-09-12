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
