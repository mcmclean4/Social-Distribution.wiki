# Get all the authors the author is following
## Endpoint: 
**`GET`** `social/api/authors/{author_id}/followers`
## Sample Request
```
GET "http://0.0.0.0:8000/social/api/authors/4/followers"
``` 
## Sample Response
```
{
    "type": "followers",
    "items": [
        {
            "id": "http://localhost:8000/social/api/authors/5",
            "type": "author",
            "displayName": "user4",
            "github": null,
            "profileImage": null,
            "host": "http://localhost:8000/social/api/"
        },
        {
            "id": "http://localhost:8000/social/api/authors/2",
            "type": "author",
            "displayName": "user1",
            "github": null,
            "profileImage": null,
            "host": "http://localhost:8000/social/api/"
        },
        {
            "id": "http://localhost:8000/social/api/authors/3",
            "type": "author",
            "displayName": "user2",
            "github": null,
            "profileImage": null,
            "host": "http://localhost:8000/social/api/"
        }
    ]
}
```
### Response codes
* `200 ok`: Followers found for that author
* `404 not found` : Author not found

# Get particular author that user is following

## Endpoint: 
**`GET`** `social/api/authors/{author_id}/followers/{foreign_author_fqid}`
## Sample Request
```
GET "http://0.0.0.0:8000/social/api/authors/4/followers/http%3A%2F%2Flocalhost%3A8000%2Fsocial%2Fapi%2Fauthors%2F3"
``` 
## Sample Response
```
{
    "type": "author",
    "id": "http://localhost:8000/social/api/authors/3",
    "host": null,
    "displayName": "user2",
    "page": null,
    "github": null,
    "profileImage": null
}
```
### Response codes
* `200 ok`: foreign author is the follower of the author
* `404 not found` : Foreign author is not the follower of the author

# Add a foreign author as a follower of the author
#### The request to follow should be in the inbox of an author

## Endpoint: 
**`PUT`** `"/social/api/authors/{author_id}/followers" \
     -H "Content-Type: application/json" \
     -d '{
           "id": "{foreign_author_fqid}"
         }'`
## Sample Request
```
PUT "http://localhost:8000/social/api/authors/2/followers" \
     -H "Content-Type: application/json" \
     -d '{
           "id": "http://localhost:8000/social/api/authors/6"
         }'
``` 
## Sample Response
```
{"message":"Follow request approved"}
```
### Response codes
* `200 ok`: foreign author is added ad a follower of the author
* `404 not found` : Follow request does not exist or failed to add follower

# Delete a foreign author as a follower of the author

## Endpoint: 
**`DELETE`** `"/social/api/authors/{author_id}/followers" \
     -H "Content-Type: application/json" \
     -d '{
           "id": "{foreign_author_fqid}"
         }'`
## Sample Request
```
DELETE "http://localhost:8000/social/api/authors/3/followers" \
     -H "Content-Type: application/json" \
     -d '{
           "id": "http://localhost:8000/social/api/authors/4"
         }'
``` 
## Sample Response
```
{"message":"Follower removed successfully"}
```
### Response codes
* `200 ok`: foreign author is removed as the follower of the author
* `404 not found` : Follower not found



