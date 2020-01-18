# Facebook Login

## STEPS

* Enable facebook authentication in  firebase
To complete set up, add this OAuth redirect URI to your Facebook app configuration
https://fir-demo-d3e68.firebaseapp.com/__/auth/handler. This is for redirect

* Get your ap Id and Secrek key from Facebook

```js
export const socialLogin = (selectedProvider) => {
  return async (dispatch, getState, { getFirebase }) => {
    const firebase = getFirebase();

    try {
      await firebase.login({
        provider: selectedProvider,
        type: "popup" //Poping up social login window
      });
    } catch (error) {
      console.log(error);
    }
  };
};

```