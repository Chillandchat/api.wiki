### Description
This is the get key endpoint, this endpoint will send the API key once called. This endpoint is used to authorise the bot CLI client. Furthermore, this endpoint only takes a 'botKey' argument for the key found in the bot utility CLI. This endpoint will return a '500' on server error, '401' on invalid bot key and '200' on success.

### Example
```js
fetch("http://<URL>/api/get-key?botKey=<YOUR_API_KEY>")
.then((res) => {
    console.log(res); 
}).catch((err) => {
    console.error(err);
});

```