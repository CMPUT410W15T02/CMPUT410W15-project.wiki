[AJAX Documentation](https://github.com/CMPUT410W15T02/CMPUT410W15-project/wiki/ajax)

[Video Demo](https://github.com/CMPUT410W15T02/CMPUT410W15-project/blob/master/docs/Video%20Demo.mp4)

[Test Cases](https://github.com/CMPUT410W15T02/CMPUT410W15-project/wiki/Test-Cases)

API Link: https://github.com/CMPUT410W15T02/CMPUT410W15-project/blob/master/social_distribution/posts/api.py

In order to authenticate to access the API, you must use HTTP Basic Authentication. The authentication header should be as follows:

    Authentication: Basic Zm9vYmFyOnBhc3N3b3Jk

Where Authentication is the header field, Basic is the type of authentication used (which in this case is HTTP Basic Authentication) and Zm9vYmFyOnBhc3N3b3Jk is a base64 encoded string.

The format of the base64 encoded string should follow:

    username:password

The username and password are given to the groups that are accessing our server's API.

We recommend adding the header to the request sent to our server's API as follows:

    import base64
    
    auth = base64.b64encode(username:password)
    request.add_header("Authorization", "Basic %s" % auth)

Without adding this Authorization header field, the API will automatically send an HTTP 401 error and refuse connection until the Authorization header includes the correct information.

All responses that contain a list of posts will be in the following format:

    {
        "posts": [
            {
                "origin": "",
                "description: "",
                "pubDate": "",
                "title":
                "author": {
                    "url": "",
                    "host": "",
                    "displayname": "",
                    "id": "",
                },
                "comments": [
                    {
                        "author": {
                            "id": "",
                            "host": "",
                            "displayname": ""
                        },
                        "comment": "",
                        "pubDate": "",
                        "guid": ""
                    }, ...
                ],
                "content": "",
                "source": "",
                "visibility": "",
                "guid": "",
                "content-type": "",
                "categories": []
            }, ...
        ]
    }
---

The following URLs are supported by the service API:

---

    http://cs410.cs.ualberta.ca:41024/api/author/posts/

This URL only accepts the GET method. If logged in, the service will return a list of posts that are visible to the currently authenticated user. 

---

    http://cs410.cs.ualberta.ca:41024/api/posts/

This URL only accepts the GET method. The service will return a list of all public posts.

---

    http://cs410.cs.ualberta.ca:41024/api/author/{AUTHOR_ID}/posts/

This URL only accepts the GET method. If logged in, the service will return a list of all posts made by AUTHOR_ID that are visible to the currently authenticated user.

---

    http://cs410.cs.ualberta.ca:41024/api/posts/{POST_ID}/

This URL accepts the GET, PUT, and POST method. With the GET method, it returns a list with a single post with the ID  specified in POST_ID. With the PUT method, it updates the post with the ID specified in the POST_ID. With the POST method, it creates a new post with the ID specified in the POST_ID. The JSON object must follow the following format: 

    {
        "title": "",
        "description": "",
        "content": "",
        "content-type": "",
    }

---

    http://cs410.cs.ualberta.ca:41024/api/friends/{FRIEND 1 ID}/{FRIEND 2 ID}/

This URL only accepts the GET method. It responds with whether FRIEND 1 and FRIEND 2 are friends, and the response is in the following format:

    {
        "query": "friends",
        "authors": [
            "FRIEND 1 ID",
            "FRIEND 2 ID"
        ],
        "friends": "YES"        # Or "NO"
    }

In the case that at least one of the two IDs do not exist, the "areFriends" field will return "NO"

---

    http://cs410.cs.ualberta.ca:41024/api/friends/{AUTHOR ID}/

This URL only accepts the POST method. It must be accompanied with a JSON object in the following format:

    {
        "query": "friends",
        "author": "AUTHOR_ID",
        "authors": [
            "AUTHOR 1 ID",
            "AUTHOR 2 ID",
            ...
        ]
    }

The service will respond with a JSON object that lists the IDs of the authors in the "authors" list that are friends with "author". The response will be in the following format:

    {
        "query": "friends",
        "author": "AUTHOR_ID",
        "friends": [
            "AUTHOR 5 ID",
            "AUTHOR 8 ID",
            ...
        ]
    }

---

    http://cs410.cs.ualberta.ca:41024/api/friendrequest/

This URL only accepts the POST method. It must be accompanied with a JSON object in the following format:

    {
        "query": "friendrequest",
        "author": {
            "id": "FRIEND REQUESTER ID",
            "host": "",
            "displayname": ""
        },
        "friend": {
            "id": "FRIEND'S ID",
            "host": "",
            "displayname": "",
            "url": ""
        }
    }

Upon success, the service will respond with a 200 OK response. It will create a friend request from "FRIEND REQUESTER" to "FRIEND". The friendship will not be established until "FRIEND" accepts "FRIEND REQUESTER"'s request.

---

    http://cs410.cs.ualberta.ca:41024/api/authors/

This URL only accepts the GET method. It returns a list of all authors on the server, in the following format:

    [
        {
            "username": "",
            "url": "",
            "host": "",
            "displayname": "",
            "id": ""
        },
        ...
    ]

---

    http://cs410.cs.ualberta.ca:41024/api/post/

This URL only accepts the POST method. It must be accompanied by a JSON object in the following format:

    {
        "title": "",
        "description": "",
        "content": "",
        "content-type": "",
    }

Upon success, the service will respond with a 200 OK response. It will create a new post as the currently authenticated user in the server with the information supplied in the JSON object.

---

    http://cs410.cs.ualberta.ca:41024/api/foaf/

This URL only accepts the POST method. It must be accompanied by a JSON object in the following format:

    {
        "query":"getpost",
        "id":"",
        "author":{
            "id":"",
            "host":"",
            "displayname":""
        },
        "friends":[
            "",
            "",
            ...
        ]
    }

Upon success, the service will respond with a list of the posts created by the author in the ["id"] field. The server will check if that ID is a friend of any of the friends given in the ["friends"] field.