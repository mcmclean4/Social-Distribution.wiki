This is the API documentation for the Social distribution
# Followers API
* [Retrieve all followers of an author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Followers-API-documentation#get-all-the-authors-the-author-is-following): **`GET`** `social/api/authors/{author_id}/followers`
* [Retrieve a followers of an author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Followers-API-documentation#get-particular-author-that-user-is-following): **`GET`** `social/api/authors/{author_id}/followers/{authors_fqid}`
* [ Add a foreign author as a follower of the author](https://github.com/uofa-cmput404/w25-project-mod-cornsilk/wiki/Followers-API-documentation#add-a-foreign-author-as-a-follower-of-the-author): **`PUT`** `"/social/api/authors/{author_id}/followers" \
     -H "Content-Type: application/json" \
     -d '{
           "id": "{foreign_author_fqid}"
         }'`  
 **Note**: The foreign authors follow request has to be in the inbox of an author

# Inbox API
* Send a like, comment, post or follow request to author: **`POST`**`social/api/authors/{author_id}/inbox`
* Get all items sent to users Inbox: **`GET`**`social/api/authors/{author_id}/inbox`
