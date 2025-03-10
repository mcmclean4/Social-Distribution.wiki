# Get all the comments by the author
## Endpoint: 
**`GET`** `social/api/authors/commented/`
## Sample Request
```
GET "http://0.0.0.0:8000/social/api/authors/1/commented/"
``` 
## Sample Response
```
    {
        "type": "comment",
        "id": "http://localhost:8000/social/api/authors/1/commented/0dccac31-cfad-4b7f-9021-db242e1e181f",
        "author": {
            "type": "author",
            "id": "http://localhost:8000/social/api/authors/1",
            "host": "http://localhost:8000/social/api/",
            "displayName": "user1",
            "github": "",
            "profileImage": "/media/images/default_profile.png",
            "page": null
        },
        "comment": "3",
        "contentType": "text/markdown",
        "published": "2025-03-09T19:48:05.237203-06:00",
        "post": "http://localhost:8000/social/api/authors/1/posts/1",
        "page": "http://localhost:8000/social/posts/1/"
    },
    {
        "type": "comment",
        "id": "http://localhost:8000/social/api/authors/1/commented/02ba54dd-89fa-44a0-af1d-80480ed1556b",
        "author": {
            "type": "author",
            "id": "http://localhost:8000/social/api/authors/1",
            "host": "http://localhost:8000/social/api/",
            "displayName": "user1",
            "github": "",
            "profileImage": "/media/images/default_profile.png",
            "page": null
        },
        "comment": "hooo",
        "contentType": "text/markdown",
        "published": "2025-03-09T19:42:05.739617-06:00",
        "post": "http://localhost:8000/social/api/authors/1/posts/1",
        "page": "http://localhost:8000/social/posts/1/"
    },
    {
        "type": "comment",
        "id": "http://localhost:8000/api/authors/1/commented/670e4b34-f16c-4757-bcea-02e865473628",
        "author": {
            "type": "author",
            "id": "http://localhost:8000/social/api/authors/1",
            "host": "http://localhost:8000/social/api/",
            "displayName": "user1",
            "github": "",
            "profileImage": "/media/images/default_profile.png",
            "page": null
        },
        "comment": "hiii",
        "contentType": "text/markdown",
        "published": "2025-03-09T01:22:01.197969-07:00",
        "post": "http://localhost:8000/social/api/authors/1/posts/1",
        "page": "http://localhost:8000/social/posts/1/"
    }
```
### Response codes
* `200 ok`: Comments found for that author
* `404 not found` : Comments not found

# Get particular comment by the author

## Endpoint: 
**`GET`** `social/api/authors/{author_id}/commented/{comment_uuid}`
## Sample Request
```
GET "http://localhost:8000/social/api/authors/1/commented/02ba54dd-89fa-44a0-af1d-80480ed1556b/"
``` 
## Sample Response
```
{
    "type": "comment",
    "id": "http://localhost:8000/social/api/authors/1/commented/02ba54dd-89fa-44a0-af1d-80480ed1556b",
    "author": {
        "type": "author",
        "id": "http://localhost:8000/social/api/authors/1",
        "host": "http://localhost:8000/social/api/",
        "displayName": "user1",
        "github": "",
        "profileImage": "/media/images/default_profile.png",
        "page": null
    },
    "comment": "hooo",
    "contentType": "text/markdown",
    "published": "2025-03-09T19:42:05.739617-06:00",
    "post": "http://localhost:8000/social/api/authors/1/posts/1",
    "page": "http://localhost:8000/social/posts/1/"
}
```
### Response codes
* `200 ok`: Comment found
* `404 not found` : Author or comment not found

# Add a comment by that author
## Endpoint: 
**`POST`** `"/social/api/authors/{author_id}/commented/" \
     -H "Content-Type: application/json" \
     -d '{
           COMMENT BODY
         }'`
## Sample Request
```
curl -X POST "http://localhost:8000/social/api/authors/1/posts/1/comments/" \
     -H "Content-Type: application/json" \
     -H "Authorization: Token YOUR_AUTH_TOKEN_HERE" \
     -d '{
         "type": "comment",
         "author": {
             "type": "author",
             "id": "http://localhost:8000/social/api/authors/1",
             "host": "http://localhost:8000/social/api/",
             "displayName": "user1",
             "github": "",
             "profileImage": "/media/images/default_profile.png",
             "page": null
         },
         "comment": "3",
         "contentType": "text/markdown",
         "post": "http://localhost:8000/social/api/authors/1/posts/1",
         "page": "http://localhost:8000/social/posts/1/"
     }'

``` 
## Sample Response
```
{"message":"Comment Added"}
```
### Response codes
* `200 ok`: foreign author is added ad a follower of the author
* `404 not found` : Follow request does not exist or failed to add follower
