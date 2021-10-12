## Steps

1. Run `node` to start an interactive shell.
2. Import `firebase` using [require](https://nodejs.org/en/knowledge/getting-started/what-is-require/).
3. Initialize the app with any necessary parameters
4. Connect to the emulator. **Note**: The emulator needs to be running (maybe via something like `yarn start` or `yarn test`).
5. Interact with the library.

## Example with Firestore
Inside the `node` interactive shell you might do:
```js
const firebase = require('firebase'); // import firebase from 'firebase'
firebase.initializeApp({projectId: 'dreamerscholars'}); // initializes the app
firebase.firestore().useEmulator('localhost', 8080); // connect to Firestore emulator
```
And then play around with it:
```js
const query = firebase.firestore().collection('scholarships');
query.orderBy('amount', 'asc').get().then((querySnapshot) => result = querySnapshot);
// do something with result which is of type
// https://firebase.google.com/docs/reference/js/v8/firebase.firestore.QuerySnapshot
```