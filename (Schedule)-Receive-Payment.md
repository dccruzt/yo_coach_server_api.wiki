* **URL:** `/api/schedule/receivepayment`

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
"id": "3324f7f7-a1be-4246-b273-ef55bf4663c6",
"credit_policy": "POST",
"unit_value": 1,
"amount": 10,
"expires_at": null,
"day_of_payment": null,
"invoices": [
  {
"id": "75f31d68-d09c-4cf7-aea0-69a744acb2e8",
"paid_at": "2017-06-03T17:31:59.7156654-03:00",
"credits_amount": 10,
"credit": null,
"created_at": "2017-06-03T17:31:59.7156654-03:00",
"update_at": "2017-06-03T17:31:59.7156654-03:00",
"remove_at": null
}
],
},
"schedule": null,
"student": null
}
```

* **Error Response:**
```json

```