# Error Codes & Messages

Defined in [`config.py`](https://github.com/saayam-for-all/spatial/blob/test/config.py) (`SAAYAM-10000`–`15000` range for Volunteer / Spatial services).

## Client Errors (4xx)

### `SAAYAM-10001`
- **HTTP Status:** `400 Bad Request`
- **Error Message:** Invalid data format. The request body must be valid JSON.
- **Action:** Provide a valid JSON object request body with `Content-Type: application/json`.

### `SAAYAM-10002`
- **HTTP Status:** `400 Bad Request`
- **Error Message:** User ID is required. The `user_id` field is missing from your request.
- **Action:** Include `user_id` (in JSON body for `POST /updateVolunteerLocation` or query string for `GET /getVolunteerLocation`).

### `SAAYAM-10003`
- **HTTP Status:** `400 Bad Request`
- **Error Message:** Unable to determine location. The provided address could not be found, and no IP location was available.
- **Action:** Provide a valid address or supply GPS `latitude` and `longitude`.

### `SAAYAM-10004`
- **HTTP Status:** `400 Bad Request`
- **Error Message:** Latitude and longitude are required.
- **Action:** Provide both `latitude` and `longitude` values.

### `SAAYAM-10005`
- **HTTP Status:** `404 Not Found`
- **Error Message:** User location not found. The requested `user_id` does not have a location in our records.
- **Action:** Verify `user_id` or call `POST /updateVolunteerLocation` first.

### `SAAYAM-10006`
- **HTTP Status:** `400 Bad Request`
- **Error Message:** Invalid coordinate type. Latitude and longitude must be numeric values.
- **Action:** Provide finite numeric values (booleans and strings are rejected).

### `SAAYAM-10007`
- **HTTP Status:** `400 Bad Request`
- **Error Message:** Invalid coordinate range. Latitude must be between -90 and 90 and longitude between -180 and 180.
- **Action:** Provide valid WGS84 GPS coordinates.

### `SAAYAM-10008`
- **HTTP Status:** `400 Bad Request`
- **Error Message:** Missing location input. Provide either latitude/longitude or a valid address.
- **Action:** Supply GPS coordinates or an address string.

### `SAAYAM-10009` *(added in SP-W2-002 / PR #70)*
- **HTTP Status:** `400 Bad Request`
- **Error Message:** Invalid search radius. The radius must be a number greater than 0 and no more than 1000 km.
- **Action:** Provide a valid positive radius (converted effective radius in km must be `> 0` and `<= 1000`).

### `SAAYAM-10010` *(added in SP-W2-002 / PR #70)*
- **HTTP Status:** `400 Bad Request`
- **Error Message:** Invalid limit. The `limit` must be a whole number between 1 and 50.
- **Action:** Provide an integer `limit` in `1..50` (default `10`).

### `SAAYAM-10011` *(added in SP-W2-002 / PR #70)*
- **HTTP Status:** `400 Bad Request`
- **Error Message:** Invalid unit. The `unit` must be either `km` or `miles`.
- **Action:** Use `"km"` (default) or `"miles"`.

---

## Server Errors (5xx)

### `SAAYAM-10500`
- **HTTP Status:** `500 Internal Server Error`
- **Error Message:** Failed to process location. An internal server error occurred while writing to the database.
- **Action:** Transaction is rolled back; check CloudWatch logs / contact backend team if the issue persists.

### `SAAYAM-10501`
- **HTTP Status:** `500 Internal Server Error`
- **Error Message:** Failed to get location. An internal server error occurred while reading from the database.
- **Action:** Contact backend team if the issue persists.

### `SAAYAM-10502`
- **HTTP Status:** `500 Internal Server Error`
- **Error Message:** Failed to find volunteers. An internal server error occurred while querying for volunteers.
- **Action:** Contact backend team if the issue persists.
