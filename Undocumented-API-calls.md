DMAIL
-----

### dmail/inbox

| Information  |   |
|---|---|
|Login required  |yes |
|Is POST         |no  |
|**Parameter list**  |  |
|visibility { "hidden", anything } |optional, filter for hidden DMails, will show both if set and not "hidden" |

Shows all messages related to your account (if you choose to copy out-going messages to your inbox they'll be listed here as well)

### dmail/hide

| Information  |   |
|---|---|
|Login required  |yes |
|Is POST         |no  |
|**Parameter list**  |  |
|id |ID of the mail to hide |

Hides DMail from your inbox

### dmail/unhide

| Information  |   |
|---|---|
|Login required  |yes |
|Is POST         |no  |
|**Parameter list**  |  |
|id |ID of the mail to hide |

Unhides DMail from your inbox

FAVORITES
-----

Workaround to check if a post was favorited: Call `post/index?tags=id:$POSTID$%20fav:$USERNAME$` then, from the `posts` tag, get the `count`-value.

### favorite/create

| Information  |   |
|---|---|
|Login required |yes |
|Is POST        |yes | 
|**Parameter list** |  |
|id |The id of the post |

Add the post with this id to your favorites

### favorite/destroy

| Information  |   |
|---|---|
|Login required |yes |
|Is POST        |yes | 
|**Parameter list** |  |
|id |The id of the post |

Remove a post from your favorites