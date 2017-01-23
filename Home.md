# Server API

## Authentication will be added later!
## For now we are only trying to get the main functionalities 

### Add RSS feed to server

PUT v0.1/api/addrss

##### Requested

    {
      "Link" : "RSS link"
    }

##### Returned

    No content, just HTTP 200 OK

### Request RSS list

POST v0.1/api/getrss

##### Requested

    No body

##### Returned

    [
      {
        "id": 1,
        "rsslink": "link"
       },
      {
        "id": 2,
        "rsslink": "link"
      }
    ]

### Request RSS data

POST v0.1/api/getrss/"id"

##### Requested

    No body

##### Returned

    [
      {
        "Title": "title",
        "Description": "description"
       },
      {
        "Title": "title",
        "Description": "description"
      }
    ]

### Delete RSS feed from server

Delete v0.1/api/delete/"id"

##### Requested

    No body

##### Returned

    No content, just HTTP 200 OK
