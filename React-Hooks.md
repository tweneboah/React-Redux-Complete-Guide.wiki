# React hooks - use v4-hooks repo

## useState()

* It helps us to use all class base features in a functional component
* useState is used to manage a state
* useState gives us an array with two variables. One variable represent the piece of state and the other is a a function that helps us to update the state
```const [age, setAge] = useState(30)```
* It returns an array with two items so we can use array destructure to grap the current state and the function to update the state

## UseEffect

* For this hook system we don't have access to any liecycle method
* useEffect comprises all the lifecycle methods
* This will run at every re-renders
* We pass a function to useEffect