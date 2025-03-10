# Get all the comments on the post
## Endpoint: 
**`GET`** `social/api/authors/{author_id}/posts/{post_id}/comments/`
## Sample Request
```
GET "http://localhost:8000/social/api/authors/1/posts/1/comments/"
``` 
## Sample Response
```
{
    "type": "comments",
    "page": 1,
    "size": 4,
    "post": "http://localhost:8000/social/api/authors/1/posts/1",
    "id": "http://localhost:8000/social/api/authors/1/posts/1/comments",
    "comments": [
        {
            "type": "comment",
            "id": "http://localhost:8000/social/api/authors/1/commented/563f60f2-5c56-4f2e-b9dd-faf1f8261f71",
            "author": {
                "type": "author",
                "id": "http://localhost:8000/social/api/authors/1",
                "host": "http://localhost:8000/social/api/",
                "displayName": "user1",
                "github": "",
                "profileImage": "/media/images/default_profile.png",
                "page": null
            },
            "comment": "345678",
            "contentType": "text/markdown",
            "published": "2025-03-10T02:14:34.493658-06:00",
            "post": "http://localhost:8000/social/api/authors/1/posts/1",
            "page": "http://localhost:8000/social/posts/1/"
        },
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
    ]
}
```
### Response codes
* `200 ok`: Comments found for that post
* `404 not found` : Comments not found

# Add a comment to the post
## Endpoint: 
**`POST`** `social/api/authors/{author_id}/posts/{post_id}/comments/" \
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
* `200 ok`: comment added to that post
* `404 not found` : author or post not found

# Get the particular comment on the post by the comment fqid
## Endpoint: 
**`GET`** `social/api/authors/{author_id}/posts/{post_id}/comments/{comment_fqid}`
## Sample Request
```
GET "http://localhost:8000/social/api/authors/1/posts/1/comments/http%3A%2F%2Flocalhost%3A8000%2Fapi%2Fauthors%2F1%2Fcommented%2F670e4b34-f16c-4757-bcea-02e865473628%2F"
```
## Sample Response
```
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
