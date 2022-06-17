# Polls
## /api/polls
### GET
* gets all polls and lazy loads related models

### POST
* creates a new Poll

## /api/polls/recent
### GET
* gets 10 most recently posted polls

## /api/polls/hot
### GET
* gets 10 most voted on polls

## /api/polls/user/:id
### GET
* gets 20 most recently posted polls by a specific user

## /api/polls/:id
### GET
* gets one specific poll based on poll id

### PUT
* edits one specific poll based on poll id

### DELETE
* deletes one specific poll based on poll id

# Comments
## /api/comments
### POST
* creates a new comments

## /api/comments/:id
### GET
* gets all comments for a particular poll based on poll id

### PUT
* edits a comment based on comment id

### DELETE
* deletes a comment based on comment id

# Votes
## /api/votes
### POST
* creates a new vote

## /api/votes/:id
### GET
* gets all votes for a specific poll based on poll id

### DELETE
* deletes a vote based on vote id

# Users
## /api/users
### POST
* creates a new user account

## /api/users/:userId
### PUT
* updates bpm for a specific user based on user id

## /api/users/:userId/image
## PUT
* updates profile image url for a specific user based on user id

# Session
## /api/session
### POST
* logs a user in as session user

### DELETE
* logs a user out