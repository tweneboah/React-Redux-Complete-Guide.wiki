# Installation

```js
/** @format */

import firebase from "firebase/app";
import "firebase/firestore";
import "firebase/database";
import "firebase/auth";
import "firebase/storage";

const firebaseConfig = {
  apiKey: "AIzaSyAwtGYJXpY_Lyuh3s9SmbrAM4gRZW1agf4",
  authDomain: "fir-demo-d3e68.firebaseapp.com",
  databaseURL: "https://fir-demo-d3e68.firebaseio.com",
  projectId: "fir-demo-d3e68",
  storageBucket: "fir-demo-d3e68.appspot.com",
  messagingSenderId: "461698938452",
  appId: "1:461698938452:web:16ad255f56c19a61995fc1"
};

firebase.initializeApp(firebaseConfig);
firebase.firestore();

export default firebase;


```

# Configure our Store
```js

/** @format */

import { createStore, applyMiddleware } from "redux";
import { composeWithDevTools } from "redux-devtools-extension";
import rootReducer from "../reducers/rootReducer";
import thunk from "redux-thunk";
import { reactReduxFirebase, getFirebase } from "react-redux-firebase";
import { reduxFirestore, getFirestore } from "redux-firestore";
import firebase from "../../app/config/firebase";

//reactReduxFirebase = our store enhancer able to get more functions ffrom firebase

//getFirebase = Able to get instance of firebase inside our actions and this will be used by our redux thunk

//reduxFirestore and getFirestore help us for bindings, thus connecting our component directly to firestore

//-----------------------------------------------
//configure store
//It takes 2 argument 1. rootReducer 2. Enhancer
// We add middlware as a second parameter
//----------------------------------------------

//------------------------------
//FIREBASE CONFIGURATION
//-------------------------------

//React redux firebase config

const rrfConfig = {
  userProfile: "users", //Users are stored  = table
  attachAuthIsReady: true, //Wait before a user is authenticated before rendering our app
  useFirestoreForProfile: true
};

export const configureStore = () => {
  //We can add more middlewares to our store

  //Thunk help us to dispatch actions for async but it can also provide more async calls by using .withExtraArgument() which we will pass our getFirebase and getFireStore

  const middlewares = [thunk.withExtraArgument({ getFirebase, getFirestore })];
  //devTool also provide composeWithDevTool so that we can add our middleware to it

  //pass our rrfConfig and our custom firebase config to our composed enhancer

  const composedEnhancer = composeWithDevTools(
    applyMiddleware(...middlewares),
    reactReduxFirebase(firebase, rrfConfig),
    reduxFirestore(firebase)
  );
  const store = createStore(rootReducer, composedEnhancer);
  return store;
};

```
# Connect it to rootReducer

```js
/** @format */

import { combineReducers } from "redux";
import eventReducer from "./eventReducers/eventReducer";
import { reducer as FormReducer } from "redux-form";
import { reducer as ToastrReducer } from "react-redux-toastr";
import { firebaseReducer } from "react-redux-firebase";

import { firestoreReducer } from "redux-firestore";

const rootReducer = combineReducers({
  events: eventReducer,
  form: FormReducer,
  toastr: ToastrReducer,
  firebase: firebaseReducer,
  firestore: firestoreReducer
});

export default rootReducer;


```
