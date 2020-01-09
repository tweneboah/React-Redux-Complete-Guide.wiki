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
