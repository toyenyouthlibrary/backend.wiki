Tries to add a user to the database. Returns a status message telling whether the request failed or succeeded.

## Parameters
* `username` (string) - The user's username (public)
* `firstname` (string) - The user's first name
* `lastname` (string) - The user's last name
* `birth` (datetime) - The user's birth date (YYYY-MM-DD HH:MM:SS)
* `sex` (integer) - The user's sex (0 = not set, 1 = male, 2 = female)
* `class` (string) - The user's class
* `school` (string) - The user's school
* `password` (string) - Password of the user
* `address` (string) - Address of the user
* `rfid` (string) - The Radio Frequency Identificator for the user
* `registered` (timestamp) - Date the user got registered

## Response
* `error` (string) - The error status text

### Example Responses

Success:
```json
{
  "error": ""
}
```
Error:
```json
{
  "error": "explication of error"
}
```