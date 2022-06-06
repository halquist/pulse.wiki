![PulseDBSchema](https://user-images.githubusercontent.com/20021488/172240201-5008d12d-89e6-4aa6-beaa-f5d7ddb6d6c1.png)

`table Users {
  id int [primary key, not null]
  username varchar(100) [not null]
  email varchar(255) [not null, unique]
  hashedPassword varchar(50) [not null]
  profileImageUrl varchar(2048) 
  createdAt timestamp [not null]
  updatedAt timestamp [not null]
}`

`table Polls {
  id int [primary key, not null]
  userId int [not null, ref: > Users.id]
  title varchar(100) [not null]
  description text [not null]
  optionOneTitle varchar(100) [not null]
  optionTwoTitle varchar(100) [not null]
  optionOneVotes integer 
  optionTwoVotes integer 
  startTime date [not null]
  endTime date [not null]
  createdAt timestamp [not null]
  updatedAt timestamp [not null]
 }`

`table Comments {
  id int [primary key, not null]
  body text [not null]
  userId int [not null, ref: > Users.id]
  pollId int [not null, ref: > Polls.id]
  topLevel boolean [not null]
  commentId int
  createdAt timestamp [not null]
  updatedAt timestamp [not null]
}`

`table Tags {
  id int [primary key, not null]
  tagName varchar(50) [not null]
  createdAt timestamp [not null]
  updatedAt timestamp [not null]
}`

`table PollTags {
  pollId int [not null, ref: > Polls.id]
  tagId int [not null, ref: > Tags.id]
}`