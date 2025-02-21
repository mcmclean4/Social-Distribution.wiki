# Get the inbox of the author
## Endpoint: 
**`GET`** `social/api/authors/{author_id}/inbox`
## Sample Request
```
GET "http://0.0.0.0:8000/social/api/authors/4/inbox"
``` 
## Sample Response
```

{
    "type": "inbox",
    "items": [
        {
            "type": "Follow",
            "summary": "user2 wants to follow user1",
            "actor": {
                "type": "author",
                "id": "http://localhost:8000/social/api/authors/3",
                "host": "http://localhost:8000/social/api/",
                "displayName": "user2",
                "github": null,
                "profileImage": null,
                "page": null
            },
            "object": {
                "type": "author",
                "id": "http://localhost:8000/social/api/authors/2",
                "host": "http://localhost:8000/social/api/",
                "displayName": "user1",
                "github": null,
                "profileImage": null,
                "page": null
            }
        },
        {
            "type": "Follow",
            "summary": "user8 wants to follow user1",
            "actor": {
                "type": "author",
                "id": "http://localhost:8000/social/api/authors/6",
                "host": "http://localhost:8000/social/api/",
                "displayName": "user8",
                "github": null,
                "profileImage": null,
                "page": null
            },
            "object": {
                "type": "author",
                "id": "http://localhost:8000/social/api/authors/2",
                "host": "http://localhost:8000/social/api/",
                "displayName": "user1",
                "github": null,
                "profileImage": null,
                "page": null
            }
        }
    ]
}

```
### Response codes
* `200 ok`: Got the items in the inbox of the author
* `404 not found` : Author not found or request failed

# Post to the inbox of the author
## Endpoint: 
**`POST`** `social/api/authors/{author_id}/inbox`
## Sample Request
```
curl -X POST "http://0.0.0.0:8000/social/api/authors/4/inbox" \
     -H "Content-Type: application/json" \
     -d '{
           "type": "Follow",
           "summary": "user8 wants to follow user3",
           "actor": {
               "type": "author",
               "id": "http://localhost:8000/social/api/authors/6",
               "host": "http://localhost:8000/social/api/",
               "displayName": "user8",
               "github": null,
               "profileImage": null,
               "page": null
           },
           "object": {
               "type": "author",
               "id": "http://localhost:8000/social/api/authors/4",
               "host": "http://localhost:8000/social/api/",
               "displayName": "user3",
               "github": null,
               "profileImage": null,
               "page": null
           }
         }'

``` 
## Sample Response
```
{"message":"Follow received and stored"}

```
### Response codes
* `200 ok`: Message posted to authors inbox
* `404 not found` : request failed
