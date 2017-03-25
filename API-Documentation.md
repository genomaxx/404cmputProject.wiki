# API Documentation

### Pagination
Any of the following requests that return multiple objects can be paginated for access.

No parameters return the first page.

Adding a page and/or size parameter to the request will give the page asked for at the given size.

Example:

`GET api/post` gives the first 20 public posts on the server

`GET api/post?size=30&page=2` gives the second 30 public posts on the server

# Currently working API calls:

## Authors

### Fields:

**id**: The URL that can be REST GET to give the author's profile

**host**: The URL of the host server the author is on

**displayName**: The name of the author (username)

**url**: The URL of the author's profile page on the host server

**github**: The url to the author's github profile

**friends**: A nested serialization of some of the author's friends' data



**To get author profile:**

`GET api/author/<AUTHOR_ID>` 

Example:

    {
    "id": "http://polar-savannah-14727.herokuapp.com/api/author/aa56662aedf944f3b62fcbf06090e902",
    "displayName": "userb",
    "host": "http://polar-savannah-14727.herokuapp.com",
    "url": "http://polar-savannah-14727.herokuapp.com/author/3",
    "github": "github.com/userb",
    "friends": [{
        "id": "http://polar-savannah-14727.herokuapp.com/api/author/efd04365-94de-41f8-8de4-5cbefbe3649a",
        "displayName": "usera",
        "host": "http://polar-savannah-14727.herokuapp.com",
        "url": "http://polar-savannah-14727.herokuapp.com/author/2",
        }]
    }

**To get an author's friends:**

`GET api/author/<AUTHOR_ID>/friends`

    {
    "friends":[{
        "id": "http://polar-savannah-14727.herokuapp.com/api/author/efd04365-94de-41f8-8de4-5cbefbe3649a",
        "displayName": "usera",
        "host": "http://polar-savannah-14727.herokuapp.com",
        "url": "http://polar-savannah-14727.herokuapp.com/author/2",
        }]
    }

## Posts

**To get the first page of all public posts on the server:**

`GET api/post`

Example:

    {
    "count": 2,
    "next": null,
    "previous": null,
    "results": [
        {
            "UID": "b0ab78b6-0a33-49bc-9745-91ee6598ea3a",
            "title": "",
            "source": "",
            "origin": "",
            "content": "smoky the bear",
            "contentType": "text/plain",
            "description": "",
            "author": {
                "UID": "efd04365-94de-41f8-8de4-5cbefbe3649a",
                "displayName": "usera",
                "host": "1e448463-189c-4c22-8628-2ea9d0b2ff11",
                "url": "http://polar-savannah-14727.herokuapp.com/author/2",
                "gitURL": ""
            },
            "categories": "",
            "unlisted": false,
            "publishDate": "2017-03-13T20:25:33.821035Z",
            "size": 20,
            "count": 1,
            "comments": [
                {
                    "UID": "25804328-bf55-496f-bdd6-77d9fb2400bd",
                    "author": {
                        "UID": "aa56662a-edf9-44f3-b62f-cbf06090e902",
                        "displayName": "userb",
                        "host": "1e448463-189c-4c22-8628-2ea9d0b2ff11",
                        "url": "http://polar-savannah-14727.herokuapp.com/author/3",
                        "gitURL": ""
                    },
                    "content": "not as good as boo boo",
                    "contentType": "text/plain",
                    "publishDate": "2017-03-13T20:26:05.820708Z"
                }
            ]
        },
        {
            "UID": "1de409ac-3266-4ba1-85e5-e73ebb43aa99",
            "title": "",
            "source": "",
            "origin": "",
            "content": "a post",
            "contentType": "text/plain",
            "description": "",
            "author": {
                "UID": "efd04365-94de-41f8-8de4-5cbefbe3649a",
                "displayName": "usera",
                "host": "1e448463-189c-4c22-8628-2ea9d0b2ff11",
                "url": "http://polar-savannah-14727.herokuapp.com/author/2",
                "gitURL": ""
            },
            "categories": "",
            "unlisted": false,
            "publishDate": "2017-03-13T20:25:28.814404Z",
            "size": 20,
            "count": 0,
            "comments": []
        }
    ]
    }

**To get a specific post:**

`GET api/post/<POST_ID>`

Example:

    {
    "UID": "b0ab78b6-0a33-49bc-9745-91ee6598ea3a",
    "title": "",
    "source": "",
    "origin": "",
    "content": "smoky the bear",
    "contentType": "text/plain",
    "description": "",
    "author": {
        "UID": "efd04365-94de-41f8-8de4-5cbefbe3649a",
        "displayName": "usera",
        "host": "1e448463-189c-4c22-8628-2ea9d0b2ff11",
        "url": "http://polar-savannah-14727.herokuapp.com/author/2",
        "gitURL": ""
    },
    "categories": "",
    "unlisted": false,
    "publishDate": "2017-03-13T20:25:33.821035Z",
    "size": 20,
    "count": 1,
    "comments": [
        {
            "UID": "25804328-bf55-496f-bdd6-77d9fb2400bd",
            "author": {
                "UID": "aa56662a-edf9-44f3-b62f-cbf06090e902",
                "displayName": "userb",
                "host": "1e448463-189c-4c22-8628-2ea9d0b2ff11",
                "url": "http://polar-savannah-14727.herokuapp.com/author/3",
                "gitURL": ""
            },
            "content": "not as good as boo boo",
            "contentType": "text/plain",
            "publishDate": "2017-03-13T20:26:05.820708Z"
        }
    ]
    }

**To get the first page of comments of a specific post:**

`GET api/post/<POST_ID>/comments`

Example:

    {
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "UID": "25804328-bf55-496f-bdd6-77d9fb2400bd",
            "author": {
                "UID": "aa56662a-edf9-44f3-b62f-cbf06090e902",
                "displayName": "userb",
                "host": "1e448463-189c-4c22-8628-2ea9d0b2ff11",
                "url": "http://polar-savannah-14727.herokuapp.com/author/3",
                "gitURL": ""
            },
            "content": "not as good as boo boo",
            "contentType": "text/plain",
            "publishDate": "2017-03-13T20:26:05.820708Z"
        }
    ],
    "size": 20
    }

# API calls to be implemented:

**To posts that are visible to the currently authenticated user:**

`GET api/author/posts`

**To get all posts made by <AUTHOR_ID> visible to the currently authenticated user**

`GET api/author/<AUTHOR_ID>/posts`

**To ask if 2 authors are friends**

`GET api/author/<authorid>/friends/<authorid2>`

**To ask if anyone in the list is a friend**

`POST api/author/<authorid>/friends`

**To make a friend request**

`POST api/friendrequest`
