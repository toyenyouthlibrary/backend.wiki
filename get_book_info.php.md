
Get all information about a specific book

## Parameters
* `rfid` (string) - The Radio Frequency identification ID of the book

## Response
* `error` (string) - The error status text
* `book` (array) - Information about the book
    * `ISBN` (string) - The International Standard Book Number of the book
    * `total_lend_time` (array) - time measured in [months, days, hours, minutes, seconds] the book has been borrowed by someone
    * `total_lend_times` (int) - times the book has been borrowed by someone
    * `borrowers` (array)
        * $i (array) - index of a user that has borrowed the book
            * `id` (int) - ID of the user
            * `username` (string) - The name of the user
            * `RFID` (string) - The Radio Frequency identification ID of the user
            * `borrowed_time` (array) - time measured in [months, days, hours, minutes, seconds] the book has been borrowed by the given user
            * `borrowed_times` (int) - times the book has been borrowed by the current user
            * `current` (boolean) - TRUE if the user is currently borrowing the book
            * `current_time` (array / boolean) - FALSE if current = FALSE, if current = TRUE: array in the same format as the other "time" arrays
### Example Responses
Success:
```json
{  
   "error":"",
   "book":{  
      "ISBN":"256-17-915-5679-7",
      "total_lend_time":{  
         "months":0,
         "days":0,
         "hours":12,
         "minutes":0,
         "seconds":8
      },
      "total_lend_times":2,
      "borrowers":[  
         {  
            "id":"1",
            "username":"jonna",
            "RFID":"1",
            "borrowed_time":{  
               "months":0,
               "days":4,
               "hours":9,
               "minutes":13,
               "seconds":44
            },
            "borrowed_times":2,
            "current":true,
            "current_time":{  
               "months":0,
               "days":3,
               "hours":21,
               "minutes":13,
               "seconds":37
            }
         }
      ]
   }
}
```
Book not existing:
```json
{  
   "error":"Boken er ikke registrert."
}
```
Book never borrowed:
```json
{  
   "error":"",
   "book":{  
      "ISBN":"966-38-151-4835-6",
      "total_lend_time":{  
         "months":0,
         "days":0,
         "hours":0,
         "minutes":0,
         "seconds":0
      },
      "total_lend_times":0,
      "borrowers":[  

      ]
   }
}
```