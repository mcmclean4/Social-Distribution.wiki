# Post API Documentation

## Base URL
`/api/posts/`

## Endpoints

### 1. List and Create Posts

**Endpoint:**
```
GET /api/posts/
POST /api/posts/
```

**Description:**
- `GET`: Retrieves a list of all posts.
- `POST`: Creates a new post.

**Request Parameters (GET):**
_None_

**Request Body (POST, JSON format):**
```json
{
  "type": "post",
  "title": "Testing 1",
  "description": "Testing with description",
  "contentType": "text/plain",
  "content": "Plain Content",
  "image": null,
  "author": {
    "type": "author",
    "id": "http://localhost:8000/social/api/authors/2",
    "displayName": "tester_1",
    "github": null,
    "profileImage": null,
    "page": null,
    "isAdmin": false
  },
  "visibility": "PUBLIC"
}
```

**Response (GET, 200 OK):**
```json
[
  {
    "type": "post",
    "title": "Testing 1",
    "id": "http://localhost:8000/social/api/authors/2/posts/1",
    "description": "Testing with description",
    "contentType": "text/plain",
    "content": "Plain Content",
    "image": null,
    "author": {
      "type": "author",
      "id": "http://localhost:8000/social/api/authors/2",
      "displayName": "tester_1",
      "github": null,
      "profileImage": null,
      "page": null,
      "isAdmin": false
    },
    "published": "2025-02-23T23:59:12.154747-07:00",
    "visibility": "PUBLIC",
    "likes": [],
    "comments": []
  }
]
```

**Response (POST, 201 Created):**
```json
{
  "type": "post",
  "title": "Testing 1",
  "id": "http://localhost:8000/social/api/authors/2/posts/2",
  "description": "Testing with description",
  "contentType": "text/plain",
  "content": "Plain Content",
  "image": null,
  "author": {
    "type": "author",
    "id": "http://localhost:8000/social/api/authors/2",
    "displayName": "tester_1",
    "github": null,
    "profileImage": null,
    "page": null,
    "isAdmin": false
  },
  "published": "2025-02-24T12:30:00Z",
  "visibility": "PUBLIC",
  "likes": [],
  "comments": []
}
```

---

### 2. Retrieve, Update, and Delete a Post

**Endpoint:**
```
GET /api/posts/<int:internal_id>/
PUT /api/posts/<int:internal_id>/
DELETE /api/posts/<int:internal_id>/
```

**Description:**
- `GET`: Retrieves a single post by its `internal_id`.
- `PUT`: Updates an existing post.
- `DELETE`: Marks a post as deleted by updating its `visibility` field to "DELETED".

**Request Parameters:**
- `internal_id` (integer) – The unique identifier for the post.

**Request Body (PUT, JSON format):**
```json
{
  "title": "Updated Title",
  "description": "Updated description",
  "contentType": "text/plain",
  "content": "Updated content."
}
```

**Response (GET, 200 OK):**
```json
{
  "type": "post",
  "title": "Testing 1",
  "id": "http://localhost:8000/social/api/authors/2/posts/1",
  "description": "Testing with description",
  "contentType": "text/plain",
  "content": "Plain Content",
  "image": null,
  "author": {
    "type": "author",
    "id": "http://localhost:8000/social/api/authors/2",
    "displayName": "tester_1",
    "github": null,
    "profileImage": null,
    "page": null,
    "isAdmin": false
  },
  "published": "2025-02-23T23:59:12.154747-07:00",
  "visibility": "PUBLIC",
  "likes": [],
  "comments": []
}
```

**Response (PUT, 200 OK):**
```json
{
  "type": "post",
  "title": "Updated Title",
  "id": "http://localhost:8000/social/api/authors/2/posts/1",
  "description": "Updated description",
  "contentType": "text/plain",
  "content": "Updated content.",
  "visibility": "PUBLIC"
}
```

**Response (DELETE, 200 OK):**
```json
{
  "type": "post",
  "title": "Testing 1",
  "id": "http://localhost:8000/social/api/authors/2/posts/1",
  "description": "Testing with description",
  "contentType": "text/plain",
  "content": "Plain Content",
  "visibility": "DELETED"
}
```

**Response Codes:**
- `200 OK` – Successfully retrieved or updated the post.
- `204 No Content` – Successfully deleted the post (visibility set to "DELETED").
- `400 Bad Request` – Invalid request payload.
- `404 Not Found` – Post not found.

## Endpoint: 
**`GET`** `social/api/authors/{AUTHOR_SERIAL}/posts/{POST_SERIAL}/image`
## Sample Request
```
GET "http://0.0.0.0:8000/social/api/authors/1/posts/{POST_SERIAL}/1"
``` 
## Sample Response
```
{
	"Content-Type": "image/png" 
	"Content-Disposition": "inline"; "filename"="example.png"
	"Content-Length": 123456  
}
```
### Response codes
* `200 ok`: Successfully retrieve the Image Post
* `404 not found` : The Image Post does not exist or the Image is an invalid URL

# Retrieves public post using the Author's serial and the Author's Post's serial
# Decoded Image Posts as an image converted to binary




## Endpoint: 
**`GET`** `social/api/posts/{POST_FQID}/image`
## Sample Request
```
GET "http://0.0.0.0:8000/api/posts/http%3A%2F%2Fnodebbbb%2Fapi%2Fauthors%2F222%2Fposts%2F249/image"
``` 
## Sample Response
```
{
	"Content-Type": "image/png" 
	"Content-Disposition": "inline"; "filename"="example.png"
	"Content-Length": 123456  
}
```
### Response codes
* `200 ok`: Successfully retrieve the Image Post
* `404 not found` : The Image Post does not exist or the Image is an invalid URL

# Retrieves public post using the Author's serial and the Author's Post's serial
# Decoded Image Posts as an image converted to binary

