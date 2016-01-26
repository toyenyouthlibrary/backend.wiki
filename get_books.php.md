
Get all stored books

## Parameters

none

## Response
* `error` (string) - The error status text
* `books` (array) - List of books
* `books`.$i.`id` (timestamp) - The ID of the book
* `books`.$i.`RFID` (string) - The Radio Frequency identification ID of the book
* `books`.$i.`ISBN` (string) - The International Standard Book Number of the book

### Example Responses
Success:
```json
{
   "error": "",
   "books": [
      {
         "id": "1",
         "RFID": "1",
         "ISBN": "256-17-915-5679-7"
      },
      {
         "id": "2",
         "RFID": "36",
         "ISBN": "038-17-788-7359-1"
      }
   ]
}
```
No books:
```json
{
   "error": "Ingen bøker er registrert."
}
```