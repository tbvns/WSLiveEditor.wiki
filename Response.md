When an action is performed, the server returns a status by default. it can be success:
```json
{
  "status": "successful"
}
```
or error:
```json
{
  "status": "error",
  "error": "InvalidJson",
  "message": "'action' field is missing or is the wrong type"
}
```