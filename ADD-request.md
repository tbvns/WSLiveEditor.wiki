# ADD Request
ADD request contains the following information:
* The type of request (ADD)
* The object to add (in object string)

#### Example of add request :
```json
{
  "action": "ADD",
  "objects": "1,1,2,60,3,90,57,1.9999"
}
```
This will add an object with the ID 1, at x=60, y=90 with the groups 1 and 9999.