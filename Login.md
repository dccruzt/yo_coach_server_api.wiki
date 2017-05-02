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
	"access_token": "UqBSWpAMunlFU8z5kNRZNF6xJ0GNdKLKZo5_5v3lQhwjwQzTpNZKrmURMlcrgkCURtPApb4-vEeWzMn4pZ_jUOGjS_x_vprnf5OWjQ7dhByMMOFiX5q7I5Yn05k3rB3RlbF0WEsZ26Y3TfP28s6FqOShm7CwPAHCnr8U0pzqqf7V83oY8jDdd_ELB5LZaNlqZIRzaoniKUX-nOvWH-VTdaS9mBZHuCwTVu6U9kPixbIJD96KWXkT2xNiIfP4XhmdoKaWHywd9XuFZLwMqgwMzTWuuQ-maqmv452hH2KFSIviNKg7XB95lORBhDqNfMblZELC-vxAVmg2SRP283i57T0DznZqfqOvrhVeeONlhdEyhiAxGHcQg3rVwQAoWk-9sFsr9U2_rZ1qxlaRCxYXE6yCJmZGDF7baUPNQcq2dPbWIS2foItLsDPGUZghCa9zzW94NYRwmfAlfUCUMfWGp8W67o9T0-c208tD7CoBCsJh_1vx3iqlAcyteSXjyrT3H3s1nsJG4X0sY-QFyS01jL9MAZzyj0PLVOBmvV97_t2VLRLar8dFl5O-_BOBBZ1JO-qcaYMBXw9xFyAlpUR8Y3NvR57auq-rsmBA-HJTiI8PmTeJLVoh1rsMl6RhZnsI",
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