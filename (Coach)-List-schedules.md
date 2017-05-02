* **URL:** `/api/coach/listSchedules`

* **Method:** `GET`

* **URL Params:** `string date`

* **Body Params:** `None`

* **Success Response:**

```json
[{
	"gym": {
		"credit": null,
		"id": "843db9e6-71f0-4501-8f50-60d332823f2e",
		"name": "StartFit 2",
		"address": "Samabaia Sul",
		"created_at": "2017-05-01T17:16:30.0808198-07:00",
		"update_at": "2017-05-01T17:16:30.0808198-07:00",
		"remove_at": null
	},
	"student_debit": null,
	"students": [{
		"user": null,
		"id": "a40d1b5c-3562-4f82-b3d3-05c19bc26d1f",
		"created_at": "2017-05-01T17:17:25.1718614-07:00",
		"update_at": "2017-05-01T17:17:25.1718614-07:00",
		"remove_at": null
	}],
	"id": "c3921c69-a5f0-46d0-8997-d02cbff7b387",
	"start_time": "2017-05-10T06:54:42-07:00",
	"end_time": "2017-05-12T09:50:00-07:00",
	"total_value": 100.0,
	"is_confirmed": true,
	"payment_state": "PENDING",
	"schedule_state": "COMPLETED",
	"credits_amount": null,
	"gym_id": "843db9e6-71f0-4501-8f50-60d332823f2e",
	"created_at": "2017-05-01T17:18:16.4347077-07:00",
	"update_at": "2017-05-01T17:44:48.0356369-07:00",
	"remove_at": null
}]
```