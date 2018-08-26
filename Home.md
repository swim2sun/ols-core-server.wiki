OLS API

## 1. 登录

* url: `api/authentication`
* method: `post`
* request body:
```json
{
  "username" : "",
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

## 2. 注册

* url: `api/authentication/regist`
* method: `post`
* request body:
```json
{
  "username" : "",
  "password" : ""
}
```
* response:
  * success 200
  ```json
  {
    "username": "student"
  }
  ```
  * fail 400
  ```json
  {
    "message": "User already exists."
  }
  ```
  