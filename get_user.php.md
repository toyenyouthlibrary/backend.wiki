Tries to retrieve a user from the database. Returns a status message telling whether the request failed or succeeded, and the actual user if succeeded.

## Parameters
* `username` (string) - The unique identifier for a user

## Response
* `error` (integer) - The error status number
* `user`(object) - The user object

Example:
```
{
  "error": "0",
  "user": {
    "username": "olanordmann",
    "firstname": "Ola",
    "lastname": "Nordmann",
    "address": null,
    "phone": null,
    "email": null,
    "birth": null
  }
}
```