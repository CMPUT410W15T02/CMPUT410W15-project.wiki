**Links to files**

* [Author's Views](https://github.com/CMPUT410W15T02/CMPUT410W15-project/blob/master/social_distribution/authors/views.py#L427)
* [Post's Views](https://github.com/CMPUT410W15T02/CMPUT410W15-project/blob/master/social_distribution/posts/views.py#L448)
* [Github Inclusion tag Template](https://github.com/CMPUT410W15T02/CMPUT410W15-project/blob/master/social_distribution/templates/github_template.html)
* [Post inclusion tag Template](https://github.com/CMPUT410W15T02/CMPUT410W15-project/blob/master/social_distribution/templates/post_template.html)
* [Sample of AJAX script](https://github.com/CMPUT410W15T02/CMPUT410W15-project/blob/master/social_distribution/templates/authors/index.html)
* [Sample of AJAX URL](https://github.com/CMPUT410W15T02/CMPUT410W15-project/blob/master/social_distribution/authors/urls.py#L22)

**Pages it works on**

* http://cs410.cs.ualberta.ca:41024
* http://cs410.cs.ualberta.ca:41024/posts/all
* http://cs410.cs.ualberta.ca:41024/posts/friends
* http://cs410.cs.ualberta.ca:41024/author/{AUTHOR_UUID}/posts/

**What it refreshes**

* The Javascript run on these specific pages (such as [this](https://github.com/CMPUT410W15T02/CMPUT410W15-project/blob/master/social_distribution/templates/authors/index.html) one) forces the page browser to get data from the specified URLs. These URLs are listed within Django's URL files and call upon functions within their specified views file and return the data to update on page. Upon success of this GET method, the Javascript function then uses the HTML DOM to update the specified ID by replacing the current data within that ID with the new data received via the GET method. This function is then set to run again at a specified interval of 60 seconds for GitHub requests and 15 seconds for internal application requests.
* The data refreshed by this Javascript function are Posts. This means when a new post is made, it will show up on a user's browser within approximately 15 seconds.