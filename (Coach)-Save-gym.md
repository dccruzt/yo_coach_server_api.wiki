* **URL:** `/api/coach/saveGym`

* **Method:** `POST`

* **URL Params:** `None`

* **Body Params:**

```json
{
	"name": "Academia Smart Fit",
	"address": "Lago Norte",
	"credit": {
		"unit_value": 12,
		"expires_at": "2017-06-23T19:25:43.511+00:00",
                                "day_of_payment": 20,
		"credit_policy": "PRE"
	}
}
```

* **Success Response:**

```json
{
	"id": "0a0a9f56-8194-4adf-ac76-864652089ee4",
	"name": "Academia Smart Fit",
	"address": "Lago Norte",
	"credit": {
		"id": "c66d4120-9f32-40a3-bffe-c56e8cd87114",
		"credit_policy": "PRE",
		"unit_value": 12.0,
		"amount": null,
		"expires_at": "2017-06-23T19:25:43.511+00:00",
		"day_of_payment": null,
		"invoices": []
	},
	"created_at": "2017-05-02T01:21:32.8350907-03:00",
	"update_at": "2017-05-02T01:21:32.8350907-03:00",
	"remove_at": null
}
```