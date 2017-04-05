A client sends a request for HTML represented in JSON, server returns posts or comments in JSON format.

User must be authenticated to receive JSON response.

An ajax request is sent every 20 seconds, and updates are performed via jquery.

## Retrieving Posts
Posts are retrieved every 20 seconds on the index page via `/author/ajaxposts/`

Posts are retrieved every 20 seconds on the profile page via `/author/<author id>/ajaxprofileposts/`

## Retrieving Comments

Comments are retrieved every 20 seconds on the post page via `/post/<post id>/ajaxcomments/`