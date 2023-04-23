### Description

This is the remove room endpoint, as the name suggests this endpoint will remove a user from the room. I know the naming is not really accurate, but bear with me for a second. Anyways, this endpoint will only need an 'id' argument which is the id of the room and a 'user' argument for the user to remove. Furthermore, the endpoint will return a status of '401' in an invalid API key, '500' on internal server error, '400' on a non-existent user and '200' on success. Finally the source file is at `/src/removeRoom.ts`.

### Example

```js
post("http://<URL>/api/remove-room?key=<YOUR_API_KEY>", {
  id: "<ID>",
  user: "<USER>",
})
  .then((res) => {
    console.log(res);
  })
  .catch((err) => {
    console.error(err);
  });
```
