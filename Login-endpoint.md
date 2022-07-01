## Login endpoint
The login endpoint is used to authenticate the user for Chill&chat, this endpoint will search the MongoDB database and find the user as well as comparing the password. The enpoint will return a status '200' on success, '400' on incorrect user credentials, '401' on invalid api key or '500' on a server processing error. You can find the endpoint's source in ```/src/endpoints/login.ts```. Furthermore, the endpoint will take 2 arguments including, 'username ' which is the username inputted by the user. And the very self explanatory 'password' argument which takes the password that was given.

### Example 
```js

post("http://<URL>/api/login?key=<YOUR_API_KEY>", {
    username: "<USERNAME>",
    password: "<PASSWORD>"
}).then((res) => {
    console.log(res);
}).catch((err) => {
    console.error(err);
});

```