Client Errors (4xx)

SAAYAM-10001
Error Message: Invalid data format.
Action: Provide data in valid JSON format.

SAAYAM-10002
Error Message: User ID is required.
Action: Include the user_id field in the request.

SAAYAM-10003
Error Message: Unable to determine location.
Action: Provide a valid address or ensure location access is available.

SAAYAM-10004
Error Message: Latitude and longitude are required.
Action: Provide both latitude and longitude values.

SAAYAM-10005
Error Message: User location not found.
Action: Ensure the user_id is correct or update the user's location first.

SAAYAM-10006
Error Message: Invalid coordinate type.
Action: Provide numeric values for latitude and longitude.

SAAYAM-10007
Error Message: Invalid coordinate range.
Action: Ensure latitude is between -90 to 90 and longitude is between -180 to 180.

SAAYAM-10008
Error Message: Missing location input.
Action: Provide either latitude/longitude or a valid address.

Server Errors (5xx)

SAAYAM-10500
Error Message: Failed to process location.
Action: Contact backend team if the issue persists.

SAAYAM-10501
Error Message: Failed to get location.
Action: Contact backend team if the issue persists.

SAAYAM-10502
Error Message: Failed to find volunteers.
Action: Contact backend team if the issue persists.