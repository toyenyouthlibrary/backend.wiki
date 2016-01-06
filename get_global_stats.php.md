Returns data from all registered users and books

## Parameters
none

## Response
* `error` (integer) - The error status number
* `total_times_lended` (int) - Total amount of times a book has been lended
* `total_time_lended` (array) - Calculated time all registered books have been lended

Examples:

Success:
```
{  
   "error":"",
   "total_time_lended":{  
      "months":1,
      "days":31,
      "hours":16,
      "minutes":54,
      "seconds":49
   },
   "total_times_lended":11
}
```
Error, no books ever lended:
```
{  
   "error":"Ingen bøker er utlånt."
}
```