### Description

This is the upload token endpoint, this endpoint will basically update the database entry for notification tokens! Which the code is stored at `/src/endpoints/uploadToken.ts` This post endpoint will require 2 parameters, a 'user' parameter for the user to apply this operation on, and a 'token' parameter for the token or data to apply on. Furthermore, this endpoint will return '208', '201' or '200' on success and '500' on error.

Here is an example on how to call this endpoint.

### Example

```js
post("http://<URL>/api/upload-token?key=<YOUR_API_KEY>", {
  user: "<USER>",
  token: "<TOKEN>",
})
  .then((res) => {
    console.log(res);
  })
  .catch((err) => {
    console.error(err);
  });
```
