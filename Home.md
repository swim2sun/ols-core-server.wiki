OLS API

## 1. Login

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

## 1. Login

* url: `api/authentication/regist`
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
  