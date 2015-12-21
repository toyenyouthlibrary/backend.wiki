Tries to add a user to the database. Returns a status message telling whether the request failed or succeeded.

## Parameters
* `username` (string) - The unique identifier for a user
* `firstname` (string) - The user's first name
* `lastname` (string) - The user's last name
* `address` (string) - The user's address
* `phone` (string) - The user's phone number
* `email` (string) - The user's email address
* `birth` (string) - The user's birth date

## Response
* `error` (integer) - The error status number
* `message` (string) - Message describing the error

Example:
```
{
  "error": "1",
  "message": "User already exists"
}
```