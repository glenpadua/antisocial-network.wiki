All responses are in JSON format

***
### POST /api/users

Create/Register a user

**Params**

**name**       _required_ 

**username**   _required_

**password**   _required_

***

### GET /api/users

Get complete user list

**Params**

_None_

***

### GET /api/users/:username

Get details of user with username (Should change it to user_id)

**Params**
 
**username**   _required_

***

### PUT /api/users/:username

Update user info (Should change this to user_id)

**Params**

**name**       _optional_ 

**username**   _required_

**password**   _optional_

***

### DELETE /api/users/:username

Delete a user (Should change this to user_id)

**Params**

**username**   _required_

***

### POST /api/posts

Create a new text post

**Params**

**description** _required_ 

***

### GET /api/posts

Get all posts

**Params**

_None_

***

### GET /api/users/:username/posts

Get all posts of user with username

**Params**

**username** _required_ 

***

### GET /api/users/:username/posts

Get all posts of user with username

**Params**

**username** _required_ 

***

***

### GET /api/posts/:post_id

Get individual post

**Params**

**post_id** _required_ 

***

***

### DELETE /api/posts/:post_id

Delete a post

**Params**

**post_id** _required_ 

***

### PUT /api/posts/:post_id/like

Delete a post

**Params**

**post_id** _required_ 

***

More to follow...