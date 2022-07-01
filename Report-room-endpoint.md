### Description 
This is the report room endpoint, this endpoint will report by emailing me the passed room when called. The endpoint will only take a 'room' argument which specifies the room to report. Furthermore, This endpoint will return a status of '401' on invalid key, '500' on server error and '200' on success. Also, the source is stored at ```/src/endpoints/reportRoom.ts```, I highly doubt that this endpoint will work for me because of the security updates by google, more info [here](https://myaccount.google.com/lesssecureapps).

### Example
```js

post("http://<URL>/api/report-room?key=<YOUR_API_KEY>", {
    room: "<ROOM_ID>"
}).then((res) => {
    console.log(res);
}).catch((err) => {
    console.error(err);
});

```