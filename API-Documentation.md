# API Documentation

### Pagination
Any of the following requests that return multiple objects can be paginated for access.

No parameters return the first page.

Adding a page and/or size parameter to the request will give the page asked for at the given size.

Example:

`GET api/posts` gives the first 20 public posts on the server

`GET api/posts?size=30&page=2` gives the second 30 public posts on the server

# Currently working API calls:

## Authors

### Fields:

**id**: The UUID that can be used to reference an author in the REST API

**host**: The URL of the host server the author is on

**displayName**: The name of the author (username)

**url**: The URL of the author's profile that a REST API GET can be done on

**github**: The url to the author's github profile

**friends**: A nested serialization of some of the author's friends' data



**To get author profile:**

`GET api/author/<AUTHOR_ID>` 

Example:

    {
    "id": "aa56662aedf944f3b62fcbf06090e902",
    "displayName": "userb",
    "host": "http://polar-savannah-14727.herokuapp.com",
    "url": "http://polar-savannah-14727.herokuapp.com/api/author/aa56662aedf944f3b62fcbf06090e902",
    "github": "github.com/userb",
    "friends": [{
        "id": "efd04365-94de-41f8-8de4-5cbefbe3649a",
        "displayName": "usera",
        "host": "http://polar-savannah-14727.herokuapp.com",
        "url": "http://polar-savannah-14727.herokuapp.com/api/author/efd04365-94de-41f8-8de4-5cbefbe3649a",
        }]
    }

**To get an author's friends:**

`GET api/author/<AUTHOR_ID>/friends`

    {
    "friends":[{
        "id": "efd04365-94de-41f8-8de4-5cbefbe3649a",
        "displayName": "usera",
        "host": "http://polar-savannah-14727.herokuapp.com",
        "url": "http://polar-savannah-14727.herokuapp.com/api/author/efd04365-94de-41f8-8de4-5cbefbe3649a",
        }]
    }

## Posts

### Fields:

**id**: The UUID that can be used to reference a post in the REST API

**title**: The Title of the post

**source**: The URL of the post on our server

**origin**: The URL of the post on the original server it was posted on

**description**: Description of the post

**contentType**: The type of the post. ex: text/plain, text/markdown, etc...

**content**: The content of the post

**author**: A nested serialization of some of the author's data (see author above)

**categories**: categories the post is tagged as

**unlisted**: a True or False value if the post is listed or unlisted. True = unlisted

**published**: date-time stamp of when the post was made

**size**: The maximum amount of comments to be displayed in the comments field

**count**: The amount of comments this post has

**comments**: A nested Serialization of some of the comments made on this post

**visibility**: A value of visibility of the post. possibilities are : PUBLIC, FRIENDS, FOAF, PRIVATE, UNLISTED

**visibleTo**: A list of authors' URIs the post is visible to if the post is PRIVATE.


**To get the first page of all public posts on the server:**

`GET api/posts`

Example:

    {
    "count": 4,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": "9c04c75bc3d349c58c92c1d81112571d",
            "title": "",
            "source": "http://calm-wave-83737.herokuapp.com/post/4",
            "origin": "http://calm-wave-83737.herokuapp.com/post/4",
            "content": "<p>hello</p>\n",
            "contentType": "text/plain",
            "description": "",
            "author": {
                "id": "db3914f8417d4f4bbdd4c0bcc648d8dd",
                "host": "http://calm-wave-83737.herokuapp.com",
                "displayName": "user2",
                "url": "http://calm-wave-83737.herokuapp.com/api/author/db3914f8417d4f4bbdd4c0bcc648d8dd"
            },
            "categories": "",
            "unlisted": false,
            "published": "2017-03-25 21:12:15.582279+00:00",
            "size": 20,
            "count": 0,
            "comments": [],
            "visibility": "PUBLIC"
        },
        {
            "id": "49fb5d219d0e45cf9695993c255f3561",
            "title": "",
            "source": "http://calm-wave-83737.herokuapp.com/post/3",
            "origin": "http://calm-wave-83737.herokuapp.com/post/3",
            "content": "<p>hey</p>\n",
            "contentType": "text/plain",
            "description": "",
            "author": {
                "id": "db3914f8417d4f4bbdd4c0bcc648d8dd",
                "host": "http://calm-wave-83737.herokuapp.com",
                "displayName": "user2",
                "url": "http://calm-wave-83737.herokuapp.com/api/author/db3914f8417d4f4bbdd4c0bcc648d8dd"
            },
            "categories": "",
            "unlisted": false,
            "published": "2017-03-25 21:00:23.978185+00:00",
            "size": 20,
            "count": 0,
            "comments": [],
            "visibility": "PUBLIC"
        },
        {
            "id": "848456deb8044de8bf4ec0b1fa498e2f",
            "title": "",
            "source": "http://calm-wave-83737.herokuapp.com/post/2",
            "origin": "http://calm-wave-83737.herokuapp.com/post/2",
            "content": "<p>hey</p>\n",
            "contentType": "text/plain",
            "description": "",
            "author": {
                "id": "db3914f8417d4f4bbdd4c0bcc648d8dd",
                "host": "http://calm-wave-83737.herokuapp.com",
                "displayName": "user2",
                "url": "http://calm-wave-83737.herokuapp.com/api/author/db3914f8417d4f4bbdd4c0bcc648d8dd"
            },
            "categories": "",
            "unlisted": false,
            "published": "2017-03-25 20:50:45.504252+00:00",
            "size": 20,
            "count": 1,
            "comments": [
                {
                    "id": "3f436fcc887544e7be0f49a8ec992296",
                    "author": {
                        "id": "db3914f8417d4f4bbdd4c0bcc648d8dd",
                        "host": "http://calm-wave-83737.herokuapp.com",
                        "displayName": "user2",
                        "url": "http://calm-wave-83737.herokuapp.com/api/author/db3914f8417d4f4bbdd4c0bcc648d8dd"
                    },
                    "comment": "alkjsfhd",
                    "contentType": "text/plain",
                    "published": "2017-03-25 20:50:58.803412+00:00"
                }
            ],
            "visibility": "PUBLIC"
        },
        {
            "id": "593b2a7c7c96476389c8c14a364bef3a",
            "title": "",
            "source": "http://calm-wave-83737.herokuapp.com/post/1",
            "origin": "http://calm-wave-83737.herokuapp.com/post/1",
            "content": "<p>hello</p>\n",
            "contentType": "text/plain",
            "description": "",
            "author": {
                "id": "1925707d0a664793a8a3fa1c7b61b871",
                "host": "http://calm-wave-83737.herokuapp.com",
                "displayName": "user1",
                "url": "http://calm-wave-83737.herokuapp.com/api/author/1925707d0a664793a8a3fa1c7b61b871"
            },
            "categories": "",
            "unlisted": false,
            "published": "2017-03-25 20:50:10.020330+00:00",
            "size": 20,
            "count": 1,
            "comments": [
                {
                    "id": "c75ae118684d4bffaedce585408bed82",
                    "author": {
                        "id": "1925707d0a664793a8a3fa1c7b61b871",
                        "host": "http://calm-wave-83737.herokuapp.com",
                        "displayName": "user1",
                        "url": "http://calm-wave-83737.herokuapp.com/api/author/1925707d0a664793a8a3fa1c7b61b871"
                    },
                    "comment": "wazzup",
                    "contentType": "text/plain",
                    "published": "2017-03-25 20:50:19.495042+00:00"
                }
            ],
            "visibility": "PUBLIC"
        }
    ]
    }

**To get a specific post:**

`GET api/posts/<POST_ID>`

Example:

    {
    "id": "9c04c75bc3d349c58c92c1d81112571d",
    "title": "",
    "source": "http://calm-wave-83737.herokuapp.com/post/4",
    "origin": "http://calm-wave-83737.herokuapp.com/post/4",
    "content": "<p>hello</p>\n",
    "contentType": "text/plain",
    "description": "",
    "author": {
        "id": "db3914f8417d4f4bbdd4c0bcc648d8dd",
        "host": "http://calm-wave-83737.herokuapp.com",
        "displayName": "user2",
        "url": "http://calm-wave-83737.herokuapp.com/api/author/db3914f8417d4f4bbdd4c0bcc648d8dd"
    },
    "categories": "",
    "unlisted": false,
    "published": "2017-03-25 21:12:15.582279+00:00",
    "size": 20,
    "count": 0,
    "comments": [],
    "visibility": "PUBLIC"
    }

**To get the first page of comments of a specific post:**

`GET api/posts/<POST_ID>/comments`

Example:

    {
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": "3f436fcc887544e7be0f49a8ec992296",
            "author": {
                "id": "db3914f8417d4f4bbdd4c0bcc648d8dd",
                "host": "http://calm-wave-83737.herokuapp.com",
                "displayName": "user2",
                "url": "http://calm-wave-83737.herokuapp.com/api/author/db3914f8417d4f4bbdd4c0bcc648d8dd"
            },
            "comment": "alkjsfhd",
            "contentType": "text/plain",
            "published": "2017-03-25 20:50:58.803412+00:00"
        }
    ],
    "size": 20
    }

**To get all posts not private or unlisted:**

`GET api/author/posts`

Example:

    {
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": "5c22281d3b6d4efbab61033e1fbe0d7f",
            "title": "",
            "source": "http://polar-savannah-14727.herokuapp.com/post/7",
            "origin": "http://polar-savannah-14727.herokuapp.com/post/7",
            "content": "<p>ljkashdf</p>\n",
            "contentType": "text/plain",
            "description": "",
            "author": {
                "id": "d797aabdd3ed4a618ec5603746c31b12",
                "host": "http://polar-savannah-14727.herokuapp.com",
                "displayName": "user2",
                "url": "http://polar-savannah-14727.herokuapp.com/api/author/d797aabdd3ed4a618ec5603746c31b12"
            },
            "categories": "",
            "unlisted": false,
            "published": "2017-03-26 00:21:22.789189+00:00",
            "size": 20,
            "count": 0,
            "comments": [],
            "visibility": "PUBLIC"
        }
    ]
    }

**To get all posts made by <AUTHOR_ID> that are not private or unlisted**

`GET api/author/<AUTHOR_ID>/posts`

Example:

    {
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": "5c22281d3b6d4efbab61033e1fbe0d7f",
            "title": "",
            "source": "http://polar-savannah-14727.herokuapp.com/post/7",
            "origin": "http://polar-savannah-14727.herokuapp.com/post/7",
            "content": "<p>ljkashdf</p>\n",
            "contentType": "text/plain",
            "description": "",
            "author": {
                "id": "d797aabdd3ed4a618ec5603746c31b12",
                "host": "http://polar-savannah-14727.herokuapp.com",
                "displayName": "user2",
                "url": "http://polar-savannah-14727.herokuapp.com/api/author/d797aabdd3ed4a618ec5603746c31b12"
            },
            "categories": "",
            "unlisted": false,
            "published": "2017-03-26 00:21:22.789189+00:00",
            "size": 20,
            "count": 0,
            "comments": [],
            "visibility": "PUBLIC"
        }
    ]
    }

**To ask if 2 authors are friends**

`GET api/author/<authorid>/friends/<authorid2>`

Example:
'GET /api/author/d797aabdd3ed4a618ec5603746c31b12/friends/bed9dac2a1294d57a6547fc7b794946b/'
    
    {
    "authors": [
        "d797aabdd3ed4a618ec5603746c31b12",
        "bed9dac2a1294d57a6547fc7b794946b"
    ],
    "friends": "True"
    }


**To make a friend request**

`POST api/friendrequest`

Example:

    {
	"friend": {
		"id":"de305d54-75b4-431b-adb2-eb6b9e546013",
		"host":"http://polar-savannah-14727.herokuapp.com",
		"displayName":"Greg Johnson",
                "url":"http://polar-savannah-14727/author/de305d5475b4431badb2eb6b9e546013",
	    },
	"author": {
		"id":"de305d54-75b4-431b-adb2-eb6b9e637281",
		"host":"http://remote-server/",
		"displayName":"Lara Croft",
                "url":"http://remote-server/author/de305d54-75b4-431b-adb2-eb6b9e546013",
	    }
    }

# YET TO BE DONE
**To ask if anyone in the list is a friend**

`POST api/author/<authorid>/friends`
