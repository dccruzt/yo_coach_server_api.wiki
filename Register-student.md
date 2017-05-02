* **URL:** `/api/coach/registerStudent`

* **Method:** `POST`

* **URL Params:** `None`

* **Body Params:**

```json
{
        "phone_number": "5561991497086",
        "name": "Daniela Carolina",
        "student_type": "MONTHLY",
        "birthday": "2017-04-28T04:48:00.511Z",
        "email": "daniela@test.com"
}
```

* **Success Response:**

```json
{
	"id": "b1736128-db89-4bd2-870a-643fc981a09d",
	"name": "Daniela Carolina",
	"email": "daniela@test.com",
	"birthday": "2017-04-28T04:48:00.511+00:00",
	"student_type": "MONTHLY",
	"phone_number": "5561991497086",
	"created_at": "2017-05-01T20:11:49.2698652-07:00",
	"update_at": "2017-05-01T20:11:49.2698652-07:00",
	"remove_at": null
}
```

* **Error Response:**
```json
{
	"code": "EXISTING_USER",
	"message": "The user can not be added because already was registred by the same coach."
}

{
	"code": "INVALID_ROL",
	"message": "The user can not be added because has a profile with no permissions."
}
```