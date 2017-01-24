# Server API

## Authentication will be added later!
## For now we are only trying to get the main functionalities 

### Add RSS feed to server

POST v0.1/api/addrss

##### Requested

    {
      "Link" : "RSS link"
    }

##### Returned

    No content, just HTTP 200 OK

### Request RSS list

GET v0.1/api/getrss

##### Requested

    No body

##### Returned

    [
      {
        "Id": 1,
        "Title": "title",
        "Description": "description"
       },
      {
        "id": 2,
        "Title": "title",
        "Description": "description"
      }
    ]

### Request RSS data

GET v0.1/api/getrss/"id"

##### Requested

    No body

##### Returned

    [
      {
        "Title": "title",
        "Description": "description",
        "Link": "link"
       },
      {
        "Title": "title",
        "Description": "description",
        "Link": "link"
      }
    ]

### Delete RSS feed from server

DELETE v0.1/api/delete/"id"

##### Requested

    No body

##### Returned

    No content, just HTTP 200 OK
