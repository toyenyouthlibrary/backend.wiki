
Lists lended books by the requested user

## Parameters
* `username` (string) - The unique identifier for a user

## Response
* `error` (string) - The error status text
* `outDate` (timestamp) - The date the user lended the book
* `inData` (timestamp) - The date the book was returned, NULL if not returned
* `RFID` (string) - The Radio Frequency IDentification of the book
* `ISBN` (string) - The International Standard Book Number of the book

### Example Responses
Success:
```json
{  
   "error":"",
   "books":[  
      {  
         "outDate":"2016-01-04 09:06:40",
         "inDate":"2016-01-04 21:57:47",
         "RFID":"1",
         "ISBN":"256-17-915-5679-7"
      },
      {  
         "outDate":"2016-01-04 07:11:30",
         "inDate":"2016-01-04 07:49:31",
         "RFID":"2147483647",
         "ISBN":"705-18-025-4788-5"
      }
   ]
}
```
No books:
```json
{  
   "error":"Brukeren har ikke lånt noen bøker."
}
```
Other error:
```json
{  
   "error":"Error String"
}
```