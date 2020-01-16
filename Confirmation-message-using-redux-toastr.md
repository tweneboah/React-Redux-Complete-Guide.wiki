# React Redux Toastr

* It has own it's reducer

## Add it to rootReducer

```js
/** @format */

import { combineReducers } from "redux";
import eventReducer from "./eventReducers/eventReducer";
import { reducer as FormReducer } from "redux-form";
import modalReducer from "../../TestComponent/Modals/modalReducer";
import { reducer as ToastrReducer } from "react-redux-toastr";
const rootReducer = combineReducers({
  events: eventReducer,
  form: FormReducer,
  modal: modalReducer,
  toastr: ToastrReducer
});

export default rootReducer;


## Put it above the App.js
```

* Add Tostr component to our root component index.js
* It came with it css styles

```js
const store = configureStore();
ReactDOM.render(
  <Provider store={store}>
    <BrowserRouter>
      <ScrollToTop>
        <ReduxToastr
          position="bottom-right"
          transitionIn="fadeIn"
          transitionOut="fadeOut"
        />
        <App />
      </ScrollToTop>
    </BrowserRouter>
  </Provider>,
  document.getElementById("root")
);
```


## Create an action to trigger it

