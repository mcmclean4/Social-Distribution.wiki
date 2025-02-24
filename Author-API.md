# Get all of the authors
## Endpoint: 
**`GET`** `social/api/authors
## Sample Request
```
GET "http://0.0.0.0:8000/social/api/authors"
``` 
## Sample Response
```
HTTP 200 OK
Allow: OPTIONS, GET
Content-Type: application/json
Vary: Accept

[
    {
        "type": "author",
        "id": "http://localhost:8000/social/api/authors/2",
        "displayName": "new_username",
        "github": null,
        "profileImage": "images/3d277b04a0caf2eab91ec9730b1c6806_QVW5Vu1.png",
        "page": null,
        "isAdmin": false
    },
    {
        "type": "author",
        "id": "http://localhost:8000/social/api/authors/3",
        "displayName": "Test_user",
        "github": null,
        "profileImage": "",
        "page": null,
        "isAdmin": false
    }
]
```
### Response codes
* `200 ok`: Found all authors

# Get data of an author

## Endpoint: 
**`GET`** `social/api/authors/{author_id}`
## Sample Request
```
GET "http://0.0.0.0:8000/social/api/authors/2"
``` 
## Sample Response
```
HTTP 200 OK
Allow: OPTIONS, GET
Content-Type: application/json
Vary: Accept

{
    "type": "author",
    "id": "http://localhost:8000/social/api/authors/2",
    "displayName": "new_username",
    "github": null,
    "profileImage": "images/3d277b04a0caf2eab91ec9730b1c6806_QVW5Vu1.png",
    "page": null,
    "isAdmin": false
}
```
### Response codes
* `200 ok`: foreign author is the follower of the author
* `404 not found`: Foreign author is not the follower of the author

