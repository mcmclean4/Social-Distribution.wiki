This is the API documentation for the Social distribution

# Author API
* [Retrieve all of author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Author-API#get-all-of-the-authors): **`GET`** `social/api/authors`
* [Retrieve an author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Author-API#get-data-of-an-author): **`GET`** `social/api/authors/{author_id}`

# Followers API
* [Retrieve all followers of an author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Followers-API-documentation#get-all-the-authors-the-author-is-following): **`GET`** `social/api/authors/{author_id}/followers`
* [Retrieve a followers of an author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Followers-API-documentation#get-particular-author-that-user-is-following): **`GET`** `social/api/authors/{author_id}/followers/{authors_fqid}`
* [ Add a foreign author as a follower of the author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Followers-API-documentation#add-a-foreign-author-as-a-follower-of-the-author): **`PUT`** `/social/api/authors/{author_id}/followers`  
 **Note**: The foreign authors follow request has to be in the inbox of an author
* [Delete a foreign author as a follower of the author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Followers-API-documentation#delete-a-foreign-author-as-a-follower-of-the-author): **`DELETE`** `/social/api/authors/{author_id}/followers`

# Inbox API
* [Get all items sent to users Inbox](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Inbox-API-documentation#get-the-inbox-of-the-author): **`GET`**`social/api/authors/{author_id}/inbox`
* [Send a like, comment, post or follow request to author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Inbox-API-documentation#post-to-the-inbox-of-the-author): **`POST`**`social/api/authors/{author_id}/inbox`

# Posts API

* [Retrieve all posts](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Post-API#1-list-and-create-posts): **`GET`** `api/posts/`  
* [Create a new post](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Post-API#1-list-and-create-posts): **`POST`** `api/posts/`  
* [Retrieve a post by ID](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Post-API#2-retrieve-update-and-delete-a-post)](#retrieve-post-by-id): **`GET`** `api/posts/{id}/`  
* [Retrieve all posts by a specific author](#retrieve-author-posts): **`GET`** `api/authors/{id}/posts/`  
* [Retrieve a specific post by an author](#retrieve-author-specific-post): **`GET`** `api/authors/{author_id}/posts/{id}/`  
* [Update a post by author](#update-post-by-author): **`PUT`** `api/authors/{id}/posts/{id}/update/`  
* [Delete a post by author](#delete-post-by-author): **`DELETE`** `api/authors/{id}/posts/{id}/delete/`
* [Retrieve image by author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Post-API#endpoint): **`GET`** `api/authors/{AUTHOR_SERIAL}/posts/{POST_SERIAL}/image`
* [Retrieve image by post ID](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Post-API#endpoint-1): **`GET`** `api/posts/{POST_FQID}/image`

# Comments API
* [Get all comments by an author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Commented-API-documentation#get-all-the-comments-by-the-author): **`GET`**`social/api/authors/{author_id}/commented/`
* [Get a particular comment by an author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Commented-API-documentation#get-particular-comment-by-the-author): **`GET`**`social/api/authors/{author_id}/commented/{comment_uuid}`
* [Add a comment by that author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Commented-API-documentation#add-a-comment-by-that-author): **`POST`**`social/api/authors/{author_id}/commented/`
* [Get all the comments on a post](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Comments-API#get-all-the-comments-on-the-post):  **`GET`**`social/api/authors/{author_id}/posts/{post_id}/comments/`
* [Add a comment to that post](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Comments-API#add-a-comment-to-the-post)  **`POST`**`social/api/authors/{author_id}/posts/{post_id}/comments/`

# Liked API
* [Get all likes by an author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Liked-API-Documentation#get-all-the-likes-by-an-author): **`GET`**`social/api/authors/{author_id}/liked/`
* [Get a particular like by an author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Liked-API-Documentation#get-particular-like-by-the-author): **`GET`**`social/api/authors/{author_id}/liked/{like_uuid}`
* [Add a like by that author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Liked-API-Documentation#add-a-like-by-that-author): **`POST`**`social/api/authors/{author_id}/liked/`

# Admin API
* [Retrieve all of author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Author-API#get-all-of-the-authors): **`GET`** `social/api/authors`
* [Retrieve an author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Author-API#get-data-of-an-author): **`GET`** `social/api/authors/{author_id}`


