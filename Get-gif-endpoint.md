### Description

This is the get gif endpoint, this endpoint will send all the gifs that showup from the search query if the search query is 'null' then the trending gif will be fetched. This endpoint will use the [GIPHY API](https://developers.giphy.com) to fetch all the gifs and forward them to the client in a giphy default schema. [more info here](https://developers.giphy.com/docs/api/schema#gif-object). The server will send a status of '401' on an invalid API key, '500' on an internal server error and '200' on success. Here is an example below:

### Example:

```js
fetch("http://<URL>/api/get-gif?key=<YOUR_API_KEY>&search=<ROOM>")
  .then((res) => {
    console.log(res);
  })
  .catch((err) => {
    console.error(err);
  });
```
