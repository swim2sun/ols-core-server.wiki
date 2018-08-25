OLS API

## 1.Register

* url: `api/authentication`
* method: `post`
* request body:
```json
{
  "name" : "",
  "password" : ""
}
```
* response:
  * success
  200
  ```json
  {
    "username": "student"
  }
  ```
  * fail
  401