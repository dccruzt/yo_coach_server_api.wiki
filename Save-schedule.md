* **URL:** `/api/coach/saveSchedule`

* **Method:** `POST`

* **URL Params:** `None`

* **Body Params:**

```json
{
        "start_time": "2017-05-28T07:48:00.511Z",
        "end_time": "2012-05-23T18:25:43.511Z",
        "total_value": 50.57,
        "gym_id": "78392b7a-d9fa-4232-b871-6bc0926ee9c9",
        "students": [{
                        "id": "7bbae282-ce01-4a35-9464-cb6a856d1f64"
                }
        ]
}
```

* **Success Response:**

```json
{
	"id": "a0a1637b-1c66-4af9-bf17-1b74483ff265",
	"start_time": "2017-05-28T07:48:00.511+00:00",
	"end_time": "2012-05-23T18:25:43.511+00:00",
	"total_value": 50.57,
	"is_confirmed": true,
	"payment_state": "PENDING",
	"schedule_state": "SCHEDULED",
	"credits_amount": null,
	"gym_id": "1d77078b-88cb-44e0-bd77-b3553ab512e1",
	"gym": {
		"credit": null,
		"id": "1d77078b-88cb-44e0-bd77-b3553ab512e1",
		"name": "Academia Smart Fit",
		"address": "Lago Norte",
		"created_at": "2017-05-01T18:20:04.5878014-03:00",
		"update_at": "2017-05-01T18:20:04.5878014-03:00",
		"remove_at": null
	},
	"students": [{
		"user": null,
		"id": "7bbae282-ce01-4a35-9464-cb6a856d1f64",
		"created_at": "2017-05-01T18:03:21.6702831-03:00",
		"update_at": "2017-05-01T18:03:21.6702831-03:00",
		"remove_at": null
	}],
	"student_debit": null,
	"created_at": "2017-05-02T00:40:45.0606771-03:00",
	"update_at": "2017-05-02T00:40:45.0606771-03:00",
	"remove_at": null
}
```

* **Error Response:**
```json

```