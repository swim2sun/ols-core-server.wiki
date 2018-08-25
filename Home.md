OLS API

## 1.Register

* url: `api/users`
* request body:

```json
{
  "name" : "",
  "password" : ""
}
```
* response:

```json
{
  errorCode: 0,
  result: {
    token: "xxxxxx"
  }
}
```