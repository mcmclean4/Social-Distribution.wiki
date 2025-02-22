This is the API documentation for the Social distribution
# Followers API
* [Retrieve all followers of an author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Followers-API-documentation#get-all-the-authors-the-author-is-following): **`GET`** `social/api/authors/{author_id}/followers`
* [Retrieve a followers of an author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Followers-API-documentation#get-particular-author-that-user-is-following): **`GET`** `social/api/authors/{author_id}/followers/{authors_fqid}`
* [ Add a foreign author as a follower of the author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Followers-API-documentation#add-a-foreign-author-as-a-follower-of-the-author): **`PUT`** `/social/api/authors/{author_id}/followers`  
 **Note**: The foreign authors follow request has to be in the inbox of an author
* [Delete a foreign author as a follower of the author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Followers-API-documentation#delete-a-foreign-author-as-a-follower-of-the-author): **`DELETE`** `/social/api/authors/{author_id}/followers`

# Inbox API
* [Get all items sent to users Inbox](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Inbox-API-documentation#get-the-inbox-of-the-author): **`GET`**`social/api/authors/{author_id}/inbox`
* [Send a like, comment, post or follow request to author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Inbox-API-documentation#post-to-the-inbox-of-the-author): **`POST`**`social/api/authors/{author_id}/inbox`
