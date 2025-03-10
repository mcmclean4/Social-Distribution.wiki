# Get all the likes by an author
## Endpoint: 
**`GET`** `social/api/authors/liked/`
## Sample Request
```
GET "http://0.0.0.0:8000/social/api/authors/1/liked/"
``` 
## Sample Response
```
{
    "type": "liked",
    "items": [
        {
            "type": "like",
            "id": "http://localhost:8000/social/api/authors/1/liked/6a707fe2-e904-43d9-8a80-00d2f5c5b9c3",
            "author": {
                "type": "author",
                "id": "http://localhost:8000/social/api/authors/1",
                "host": "http://localhost:8000/social/api/",
                "displayName": "user1",
                "github": "",
                "profileImage": "/media/images/default_profile.png",
                "page": null
            },
            "object": "http://localhost:8000/api/authors/1/commented/670e4b34-f16c-4757-bcea-02e865473628",
            "published": "2025-03-09T01:27:10.766903-07:00"
        }
    ]
}
```
### Response codes
* `200 ok`: Likes found for that author
* `404 not found` : Likes not found

# Get particular Like by the author

## Endpoint: 
**`GET`** `social/api/authors/{author_id}/liked/{like_uuid}`
## Sample Request
```
GET "http://localhost:8000/social/api/authors/1/liked/6a707fe2-e904-43d9-8a80-00d2f5c5b9c3/"
``` 
## Sample Response
```
{
    "type": "like",
    "id": "http://localhost:8000/social/api/authors/1/liked/6a707fe2-e904-43d9-8a80-00d2f5c5b9c3",
    "author": {
        "type": "author",
        "id": "http://localhost:8000/social/api/authors/1",
        "host": "http://localhost:8000/social/api/",
        "displayName": "user1",
        "github": "",
        "profileImage": "/media/images/default_profile.png",
        "page": null
    },
    "object": "http://localhost:8000/api/authors/1/commented/670e4b34-f16c-4757-bcea-02e865473628",
    "published": "2025-03-09T01:27:10.766903-07:00"
}
```
### Response codes
* `200 ok`: Like found
* `404 not found` : Author or Like not found

# Add a Like by that author
## Endpoint: 
**`POST`** `"/social/api/authors/{author_id}/liked/" \
     -H "Content-Type: application/json" \
     -d '{
           LIKE BODY
         }'`
## Sample Request
```
curl -X POST "http://localhost:8000/social/api/authors/1/posts/1/comments/" \
     -H "Content-Type: application/json" \
     -H "Authorization: Token YOUR_AUTH_TOKEN_HERE" \
     -d '{
    "type": "like",
    "author": {
        "type": "author",
        "id": "http://localhost:8000/social/api/authors/1",
        "host": "http://localhost:8000/social/api/",
        "displayName": "user1",
        "github": "",
        "profileImage": "/media/images/default_profile.png",
        "page": null
    },
    "object": "http://localhost:8000/api/authors/1/commented/670e4b34-f16c-4757-bcea-02e865473628",
     }'

``` 
## Sample Response
```
{"message":"Like Added"}
```
### Response codes
* `200 ok`: Like added to the object
* `404 not found` : Object not found
