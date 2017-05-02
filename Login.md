* **URL:** `/login`

* **Method:** `POST`

* **URL Params:** `None`

* **Body Params:**

```json
grant_type=password&username=55619855572270&password=password
```

* **Success Response:**

```json
{
	"access_token": "UqBSWpAMunlFU8z5kNRZNF6xJ0GNdKLKZo5_5v3lQhwjwQzTpNZKrmURMlcrgkC...",
	"token_type": "bearer",
	"expires_in": 2591999,
	"id": "ca2d6996-db64-4c07-be4e-f736ee87c766",
	"type": "CO",
	"user_name": "5561985557227",
	"name": "Jonathan Nobre Ferreira",
	"email": "",
	"birthday": "1/1/0001 12:00:00 AM +00:00",
	"picture": "",
	".issued": "Tue, 02 May 2017 03:02:40 GMT",
	".expires": "Thu, 01 Jun 2017 03:02:40 GMT"
}
```
* **Error Response:**
```json
{
	"code": "INVALID_LOGIN",
	"message": "The user name or password is incorrect."
}
```