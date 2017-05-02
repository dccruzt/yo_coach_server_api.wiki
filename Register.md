* **URL:** `/api/account/register`

* **Method:** `POST`

* **URL Params:** `None`

* **Body Params:**

```json
{
	"phone_number": "5561991497085",
	"password": "password",
	"name": "Daniela Cruz"
}
```

* **Success Response:**

```json
{
	"id": "cf3c0d6b-ac3c-493c-9aad-281363885ac6",
	"time_to_cancel": 0,
	"is_visible_for_clients": true,
	"has_penality": null,
	"user": {
		"name": "Daniela Cruz",
		"type": "CO",
		"picture": null,
		"birthday": null,
		"email": null,
		"email_confirmed": false,
		"user_name": "5561991497085"
	},
	"schedules": [],
	"gyms": [],
	"created_at": "2017-04-30T21:24:37.7127152-07:00",
	"update_at": "2017-04-30T21:24:37.7127152-07:00",
	"remove_at": null
}
```

* **Error Response:**
```json
{
	"code": "INVALID_ACCOUNT",
	"message": "Name 5561991497085 is already taken., "
}
```