Returns data of each user, if it fails, returns errors as every other page

## Parameters
* `username` (string) - The unique identifier for a user
or
* `rfid` (string) - The Radio Frequency identification ID of the book

## Response
* `error` (integer) - The error status number
* `rfid` (string) - The Radio Frequency identification ID of the book
* `userID` (string) - The ID of the user in our user table
* `username` (string) - The name of the user
* `total_times_borrowed` (int) - Total amount of times this user has borrowed a book
* `total_time_borrowed` (array) - Calculated time the user has been borrowing books, live updated

### Example Responses

Success:
```json
{  
   "rfid":"1",
   "userID":"1",
   "username":"jonna",
   "total_times_borrowed":7,
   "total_time_borrowed":{  
      "months":0,
      "days":11,
      "hours":1,
      "minutes":33,
      "seconds":22
   },
   "error":""
}
```
Error, user not found:
```json
{
   "error":"Klarte ikke å finne informasjon om brukeren."
}
```