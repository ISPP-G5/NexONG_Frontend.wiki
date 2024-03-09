# How to connect with the backend?
At the moment the API that the backend it is implementing it is not deploy so right now we will work with the local host of the API.
1. The first step consist on installing the backend. Please follow the instructions given in the readme of the repository of the backend.
2. Once the installation it is done and complete and working (the server must be running so it works with the frontend).
3. Make sure you are working with the last version of the develop branch in order to have the last updates of the API.
4. In the frontend, we are going to use the library axios for the calls to the API. Here below you will see and example of how a call it is done.
  ```javascript
axios.get(`${API_ENDPOINT}users/`)
    .then(response => {
        console.log(response.data);
    }, error => {
        console.error(error);
    });
```



5. In every file where the API it is going to be used this constant **must be created** `const API_ENDPOINT = process.env.REACT_APP_API_ENDPOINT`
6. The URL of the API it is defined in a .env for production and development (one it is used for npm start and the other for npm build, needed for the deploy)
7. In order to call a specific API for example users you could directly say:
 ```javascript
axios.get(`${API_ENDPOINT}users/`)
    .then(response => {
        console.log(response.data);
    }, error => {
        console.error(error);
    });
```
And the users API will be accessed. This applies for every API defined.
You can check if the connection with the APIs of the backend work correctly by entering the console in the browser while you are in the home page and if it is working then it should appears the APIs printed in the console.