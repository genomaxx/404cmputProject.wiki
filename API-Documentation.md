# API Documentation

###Pagination
Any of the following requests that return multiple objects can be paginated for access.

No parameters return the first page.

Adding a page and/or size parameter to the request will give the page asked for at the given size.

ex:

`GET service/post` gives the first 20 public posts on the server

`GET service/post?size=30&page=2` gives the second 30 public posts on the server

# Currently working API calls:

## Authors

To get author profile:

`GET service/author/<AUTHOR_ID>`

To get an author's friends:

`GET service/author/<AUTHOR_ID>/friends`

## Posts

To get the first page of all public posts on the server:

`GET service/post`

To get a specific post:

`GET service/post/<POST_ID>`

To get the first page of comments of a specific post:

`GET service/post/<POST_ID>/comments`

# API calls to be implemented:

To posts that are visible to the currently authenticated user

`GET service/author/posts`

To get all posts made by <AUTHOR_ID> visible to the currently authenticated user

`GET service/author/<AUTHOR_ID>/posts`

To ask if 2 authors are friends

`GET http://service/author/<authorid>/friends/<authorid2>`

To ask if anyone in the list is a friend

`POST to http://service/author/<authorid>/friends`

To make a friend request

`POST to http://service/friendrequest`
