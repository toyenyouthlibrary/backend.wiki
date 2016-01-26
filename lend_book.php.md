Tries to lend a book. Returns a status message telling whether the request failed or succeeded.

## Parameters
* `book_rfid` (string) - The unique identifier for a book
* `user_rfid` (string) - The rfid of a user


## Response
* `error` (string) - The error status text

### Response Examples
```json
{
  "error": "some string"
}
```