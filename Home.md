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

POST v0.1/api/getlist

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