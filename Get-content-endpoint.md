### Description
This is the get content endpoint, this endpoint will send the file from the server once called. This endpoint will accept an 'id' argument for the id of the image and a 'user' argument for the user folder to search in. Furthermore, this endpoint will return a status of '401' on an invalid API key, '200' on success, '400' on an invalid image path/id and '500' on an internal server error. The source code of this endpoint can be found at ```/src/endpoints/getContent.ts```.

### Example
```js
fetch("http://<URL>/api/get-content?key=<YOUR_API_KEY>&user=<USER>&id=<ID>")
.then((res) => {
    console.log(res);
}).catch((err) => {
    console.error(err);
});
```