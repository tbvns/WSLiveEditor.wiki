# REMOVE Request
REMOVE request contains the following information:
* The type of request (REMOVE)
* The group ID to remove
* Optional: The close key (close the connection after sending the message)
#### Example of remove request :
```json
{
  "action": "REMOVE",
  "group": 9999
}
```
This will remove every object with the group 9999.