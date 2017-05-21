* **URL:** `/api/schedule/markAsCompleted`

* **Method:** `POST`

* **URL Params:** `None`

* **Body Params:**

```json
{
        "id": "1db19282-bbfb-4ea4-88d9-00aa186e1e6f",
        "credits_amount": 3.5
}
```

* **Success Response:**

```json
{
	"gym": {
		"credit": {
			"invoices": [{
				"id": "bf089c0e-5508-4bd3-be46-bbdaa43199d6",
				"paid_at": null,
				"credits_amount": 3.5,
				"created_at": "2017-05-01T21:02:16.7141778-03:00",
				"update_at": "2017-05-01T21:02:16.7141778-03:00",
				"remove_at": null
			}],
			"id": "a78f9ffe-d0b4-4a63-abd5-84cd0833bdec",
			"credit_policy": "PRE",
			"unit_value": 12.0,
			"amount": 3.5,
			"expires_at": "2017-06-23T19:25:43.511+00:00",
			"day_of_payment": null
		},
		"id": "1d77078b-88cb-44e0-bd77-b3553ab512e1",
		"name": "Academia Smart Fit",
		"address": "Lago Norte",
		"created_at": "2017-05-01T18:20:04.5878014-03:00",
		"update_at": "2017-05-01T18:20:04.5878014-03:00",
		"remove_at": null
	},
	"student_debit": null,
	"students": [],
	"id": "1db19282-bbfb-4ea4-88d9-00aa186e1e6f",
	"start_time": "2017-05-28T07:48:00.511+00:00",
	"end_time": "2012-05-23T18:25:43.511+00:00",
	"total_value": 10.57,
	"is_confirmed": true,
	"payment_state": "PENDING",
	"schedule_state": "COMPLETED",
	"credits_amount": null,
	"gym_id": "1d77078b-88cb-44e0-bd77-b3553ab512e1",
	"created_at": "2017-05-01T20:43:55.6045131-03:00",
	"update_at": "2017-05-01T21:02:16.5998239-03:00",
	"remove_at": null
}
```