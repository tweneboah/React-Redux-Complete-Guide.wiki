# Redux Basics

## Actions

* This is a functions that returns an object
* It must have a type property but payload is optional
* Name Exports help us to export many actions from a single file
* mapStateToProps first goes to the rootReducer and the actual reducer to grab their properties
* Action creators can return an object or function/dispatch/redux-thunk

``javascript

```
## Reducers

* This accepts the current state and an action
* It's also function that returns an object.
* It can returns either object or an array of object

## Provider

* This store all our states and provide the sate to our react app.
* The provider is a function that requires a store
* Create a separate file as store.js
* Import  createStore and applyMiddleware from redux as import ( createStore, applyMiddleware ) from 'redux'
* Pass rootReducer and applyMiddleware to it and this applyMiddleware also 
           receives any middleware. but remember when applying a middleware to 
           applyMiddleware you need to spread it as const store = createStore(rootReducer, applyMiddleware(...middlewares));


## connect function

* This is use to connect a component that need a state from our store
* Go to a component that need a state from our store and import the connect function as 
       import ( connect ) from 'react-redux';
* Next make the component a high order component
* high order component is a component that accepts a fucntion and that function
        will add more functions to that component and that component returns a modified component
* The function will create is call mapStateToProps and Pass this to the connect function
* The connect function accepts two arguements thus a state/mapStateToProps and an action


## mapStateToProps

* This is a functions that returns a state/object from our redux store and get it
          into our various components
* Now this data from the return of mapStateToProps is available in that component as props.currentUser


## Redux Thunk

* This wait until a request is finish before dispatching it since actions must retrns an object maybe by the time action creator is invoked the request hasn't been finished



