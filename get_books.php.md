
Get all stored books

## Parameters

none

## Response
* `error` (string) - The error status text
* `books` (array) - The date the user lended the book
* `books`.`id` (timestamp) - The ID of the book
* `books`.`RFID` (string) - The Radio Frequency identification ID of the book
* `books`.`ISBN` (string) - The International Standard Book Number of the book

Examples:

Success:
```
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
```
{
   "error": "Ingen bøker er registrert."
}
```