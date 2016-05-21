DMAIL
-----

### dmail/inbox

Login required: yes
Is Post: no

Shows all messages related to your account (if you choose to copy out-going messages to your inbox they'll be listed here as well)

FAVORITES
-----

Workaround to check if a post was favourited: Call `post/index?tags=id:$POSTID$%20fav:$USERNAME$` then, from the `posts` tag, get the `count`-value.

### favorite/create

Login required: yes
Is Post: yes
Parameter:
* id - The id of the post

Add the post with this id to your favorites

### favorite/destroy

Login required: yes
Is Post: yes
Parameter:
* id - The id of the post

Remove a post from your favourites