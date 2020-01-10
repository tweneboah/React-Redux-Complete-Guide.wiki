# CRUD USING HOOKS
## Our Components

***
### Dashboard Components:
 * This is where the parent data lives and it renders other components too_

### Form Component
* This is where the form data lives_

### EventList Component:
* This is a component the parent component will pass the data to and this will pass it to it's child component

### EventListItem component
* This component will render by EventList Component and this component takes individual object data to render so in case we want to render a function that takes a single object as argument this is the right place to fire the function

# Dashboard Components
```


## UPDATING DATA
1. Create your parent/actual data 
2. Create a sub-state and that state is what it will represent a single data and that data is when a user clicks on view more for example

3. Our main target is to take a dynamic data from parent data and pass it to the form component state and use component lifecycle to update the form state and in the form field we can populate their values using ```value = {title.value}```



# Method 1

```js
/** @format */

import React, { useState } from "react";

const AddUserForm = (props) => {
  //InitialState
  const initialFormState = {
    id: null,
    name: "",
    username: ""
  };

  const [user, setUser] = useState(initialFormState);

  const handleInputChange = (event) => {
    const { name, value } = event.target;
    setUser({ ...user, [name]: value });
  };

  return (
    <form
      onSubmit={(event) => {
        event.preventDefault();
        if (!user.name || !user.username) return;

        props.addUser(user);
        setUser(initialFormState);
      }}
    >
      <label>Name</label>
      <input
        type="text"
        name="name"
        value={user.name}
        onChange={handleInputChange}
      />
      <label>Username</label>
      <input
        type="text"
        name="username"
        value={user.username}
        onChange={handleInputChange}
      />
      <button>Add new user</button>
    </form>
  );
};

export default AddUserForm;

```
```js
import React, { useState } from "react";

function App() {

  const [fullName, setfullName] = useState({
    fName: '',
    lName: ''
  });



  const handleFormSubmit = (e) => {
    e.preventDefault();
    console.log(fullName)

  }

  const handleInputChange = (e) => {

    const { name, value } = e.target

    //Never use event in setState so we have to destructure it and grab the name and the value

    //javascript treate variable names in object as strings but in our case we want to update the name in the target so we will

    setfullName((preValue) => {
      return {
        ...preValue,
        [name]: value
      }
    })


  }


  return (
    <div className="container">
      <h1>Hello {fullName.fName} - {fullName.lName} </h1>
      <form onSubmit={handleFormSubmit}>
        <input name="fName" placeholder="First Name" value={fullName.fName} onChange={handleInputChange} />
        <input name="lName" placeholder="Last Name" value={fullName.lName} onChange={handleInputChange} />
        <button type='submit'>Submit</button>
      </form>
    </div>
  );
}

export default App;


```
