### Description

This is the unfollow user endpoint, this endpoint will update the follower count and the following array in the MongoDB database, hence the name. This endpoint's source code is at `/endpoints/unfollowUser.ts`. Furthermore, this endpoint will expect a 'targetUser' argument for the user to unfollow and a 'user' argument for the user that is unfollowing. Finally, this endpoint will return a status of '401' on an invalid API key, '500' on an internal server error and '200' on success.

### Example

```js
post("http://<URL>/api/unfollow-user?key=<YOUR_API_KEY>", {
  targetUser: "<TARGET_USER>",
  user: "<USER>",
})
  .then((res) => {
    console.log(res);
  })
  .catch((err) => {
    console.error(err);
  });
```
