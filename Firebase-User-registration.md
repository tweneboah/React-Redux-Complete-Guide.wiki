## firebase Reducer

* firebase auth: It's the authentication area for firebase, it has the login user crendetals

* These auth profile in the firebase there is nothing we can add to these fields


* Under the firebase profile which was created by our configuration

```js

const rrfConfig = {
  userProfile: "users", //Users are stored  = table
  attachAuthIsReady: true, //Wait before a user is authenticated before rendering our app
  useFirestoreForProfile: true
};
```

This is where we will add more fields to our profile

