# Redux Basics

## Actions

* This is a functions that returns an object
* It must have a type property but payload is optional
* Name Exports help us to export many actions from a single file
* mapStateToProps first goes to the rootReducer and the actual reducer to grab their properties
* Action creators can return an object or function/dispatch/redux-thunk

```javascript
export  const fetchPosts = () => {
     return function(dispatch) {
         axios.get('https://jsonplaceholder.typicode.com/posts')
         .then(res => {
             dispatch({
                 type: 'FETCH_POSTS',
                 payload: res.data
             })
         })
     }
}

```
## Reducers

* This accepts the current state and an action
* It's also function that returns an object.
* It can returns either object or an array of object

```javascript
const INITIAL_STATE = {
    posts: []
}
const postReducers = (state = INITIAL_STATE, action) => {
     switch(action.type) {
         case 'FETCH_POSTS':
             return {
                 ...state,
                 posts: action.payload
             }
             default:
                 return state
     }
};
export default postReducers;
```
## root reducer
```javascript
export default combineReducers({
     posts: postReducers
})
```
## Provider

* This store all our states and provide the sate to our react app.
* The provider is a function that requires a store
* Create a separate file as store.js
* Import  createStore and applyMiddleware from redux as import ( createStore, applyMiddleware ) from 'redux'
* Pass rootReducer and applyMiddleware to it and this applyMiddleware also 
           receives any middleware. but remember when applying a middleware to 
           applyMiddleware you need to spread it as const store = createStore(rootReducer, applyMiddleware(...middlewares));

```javascript
import { Provider } from 'react-redux';
import store from './redux/store'

ReactDOM.render(
 <Provider store = {store}>
   <App />
</Provider>, document.getElementById('root'));

```

## connect function

* This is use to connect a component that need a state from our store
* Go to a component that need a state from our store and import the connect function as 
       import ( connect ) from 'react-redux';
* Next make the component a high order component
* high order component is a component that accepts a fucntion and that function
        will add more functions to that component and that component returns a modified component
* The function will create is call mapStateToProps and Pass this to the connect function
* The connect function accepts two arguements thus a state/mapStateToProps and an action

```javascript
import React, { useState, useEffect } from 'react';
import { connect } from 'react-redux';
import {fetchPosts } from '../redux/actions/index'

const PostList = (props) => {
    //State
    const [posts, setPost] = useState([])


    //Calling the action creator
    useEffect(() => {
        props.fetchPosts()
    },[]);

    //Updating state
    useEffect(() => {
        setPost(props.state)
    })
    console.log(posts)
  return (
    <div>
      <h2>List of posts</h2>
      <h3>The total post is {posts.length}</h3>

      {posts.map((post) => {
          return(
              <div key = {post.id}>
               <h4>{post.title}</h4>
               <p>{post.body}</p>
              </div>
            )
          })}
    </div>
  )
}

const mapStateToProps = (state) => {
  return {
      state: state.posts.posts
  }
}

export default connect(mapStateToProps, {fetchPosts}) (PostList)

```

## mapStateToProps

* This is a functions that returns a state/object from our redux store and get it
          into our various components
* Now this data from the return of mapStateToProps is available in that component as props.currentUser

```javascript
const mapStateToProps = (state) => {
  return {
      state: state.posts.posts
  }
}

export default connect(mapStateToProps, {fetchPosts}) (PostList)

```

## Redux Thunk

* This wait until a request is finish before dispatching it since actions must retrns an object maybe by the time action creator is invoked the request hasn't been finished



