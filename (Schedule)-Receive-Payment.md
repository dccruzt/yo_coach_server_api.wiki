* **URL:** `/api/student_schedule/`

* **Method:** `POST`

* **URL Params:** `None`

* **Body Params:**

```json
{
	"schedule_id": "0e52fc64-f5a9-4e6b-bb21-3b0506f0ec9a",
	"credits_amount": 10,
	"student_id": "7bbae282-ce01-4a35-9464-cb6a856d1f64"
}
```

* **Success Response:**

```json
{
	"schedule_id": "0e52fc64-f5a9-4e6b-bb21-3b0506f0ec9a",
	"student_id": "7bbae282-ce01-4a35-9464-cb6a856d1f64",
	"balance": {
		"id": "98bec4ed-0e4c-475a-a093-b4bd1612a9be",
		"credit_policy": "POST",
		"unit_value": 1,
		"amount": 10,
		"expires_at": null,
		"day_of_payment": null,
		"invoices": [{
			"id": "f3251a8b-9daf-4ff7-89d8-ef4a5750bfaa",
			"paid_at": "2017-06-03T18:22:46.0843393-03:00",
			"credits_amount": 10,
			"credit": null,
			"created_at": "2017-06-03T18:22:46.0843393-03:00",
			"update_at": "2017-06-03T18:22:46.0843393-03:00",
			"remove_at": null
		}]
	},
	"schedule": null,
	"student": null
}
```

* **Error Response:**
```json

```