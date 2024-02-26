# ADD Request
ADD request contains the following information:
* The type of request (ADD)
* The object to add (in object string)
* Optional: The 'close' key (close the connection after sending the message)

#### Example of add request :
```json
{
  "action": "ADD",
  "objects": "1,1,2,60,3,90,57,1.9999",
  "close": true
}
```
This will add an object with the ID 1, at x=60, y=90 with the groups 1 and 9999 then close the connection.

You can learn about object string on the [gddocs](https://wyliemaster.github.io/gddocs/#/resources/client/level-components/level-object?id=object-string). For the updated version, go on the [gd-info-explorer](https://flowvix.github.io/gd-info-explorer/).