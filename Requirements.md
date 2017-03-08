# Requirements

   - [ ] Implement the webservice as described in the user stories
   - [ ] Provide a webservice interface that is restful
   - [ ] Provide a web UI interface that is usable
   - [ ] Prove your project by connecting with at least 2 other
     groups.
   - [ ] Make a video demo of your blog (desktop-recorder is ok)
   - [ ] Make a presentation about your blog
   - [ ] Follow the guidelines in the example-article.json for the
     URLs and services
   - [ ] friend querying via POSTs to http://service/friends/userid
   - [ ] friend2friend querying via GETs to http://service/friends/userid1/userid2
   - [ ] implement author profiles via http://service/author/userid
   - [ ] Enforce some authentication
     - Consider HTTP Basic Auth
   - [ ] implement a restful API for http://service/posts/postid
     - a PUT should insert/update a post
     - a POST should insert the post 
     - a GET with a postfixed "postid" should return the post
     - a GET without a postfixed "postid" should return a list of all "PUBLIC" visibility posts on your node
     - implement an alias http://service/post/postid for Winter 2015 term projects.
   - [ ] FOAF verification involves the 3 hosts of the 3 friends
     A->B->C assuming A B C reside on different hosts.
   - [ ] Allow users to accept or reject friend requests
   - [ ] friend requests can be made by POSTing a friend request to 
     http://service/friendrequest
   - [ ] http://service/author/posts (posts that are visible to the currently authenticated user)
   - [ ] http://service/author/{AUTHOR_ID}/posts (all posts made by {AUTHOR_ID} visible to the currently authenticated user)
   - [ ] Images get the same protection that posts get as they are POSTS   \

Tree with required URL's:

<pre>

//service
|--/friendrequest {friend requests can be made by POSTing}
|--/post
|  `--/postid {alias for Winter 2015 term projects}
|--/posts
|  `--/postid {implement a restful API}
|--/friends
|  `--/userid {friend querying via POSTs}
|     `--/userid2 {friend2friend querying via GETs}
`--/author
   |--/posts {posts that are visible to the currently authenticated user}
   |--/userid {author profiles}
   `--/AUTHOR_ID
      `--/posts {all posts made by {AUTHOR_ID} visible to the currently authenticated user}

</pre>