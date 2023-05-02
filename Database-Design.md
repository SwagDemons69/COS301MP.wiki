# Database Design

## Notes

User starts with 336 hours of time when creating account.

### Data Engineers Notes

Any field value written as /\*\<tableName>\*/ indicates a reference to the table by the object's _id field.

## Database Planning

### User

- Username (string)
- Name (string)
- Email (string)
- Password (string)
- Bio (string)
- Profile Picture (string)
- Province (string) Will be in the list {gp, nw, ec, wc, nc, lp, mp, kzn, fs}
- Time of expiry (UNIX timestamp as int)
- Followers (array[User])
- Following (array[User])
- Likes Left (int)
- Dislikes Left (int)
- Comments Likes Left (int)
- notPublic (boolean)
- Blocked Users (array[User])
- Number of Posts (int)

#### User's Sub-collections

- Posts (subcollection of Post)
- Chats (subcollection of Chat)
- Notifications (subcollection of Notification)
- Follow Requests (sucollection of User)

```json

"user" : {
    "user_id" : 1,
    "username": "UserName",
    "name": "Name Surname",
    "email": "email@example.com",
    "password": "pa5sW0rd_ha5h", // hashed password
    "bio" : "bio of the user",
    "profilePicturePath" : "C:\\path\to\\image.ext",
    "province" : "province abbreviation",
    "timeOfExpiry": 420, // UNIX time code indicating when the account will expire
    "likesLeft": 10,
    "dislikesLeft" : 10,
    "commentLikesLeft" : 10,
    "notPublic": true, // whether the account is public or private
    "followers": [/*User*/],
    "following": [/*User*/],
    "blocked" : [/*User*/],
    "numPosts" : 0
}

```

### Post

- UserId (int)
- Title (string)
- Content (path to image or video)
- Description (string)
- Number of Likes (int)
- TimeStamp (int)
- Share Count (int)
- Kronos (int)
- Number of root Comments (int)
- Tags (array[string])
- Tagged Users (array[User])

#### Post's Sub-collections

- Likes (subcollection of postLike)
- Dislikes (subcollection of postDislike)
- Comments (subcollection of RootComment)

```json

"post" : {
    "post_id": 1,
    "user_id": /*User*/,
    "title": "Title of the post",
    "content" : "C:\\path\to\\imageOrVideo.ext",
    "desc": "Caption of the post",
    "likes": 0,
    "timeStamp": 1234567890,
    "shares" : 0,
    "kronos" : 0,
    "numRootComments": 5,
    "tags": [/*String*/], // Max 3
    "taggedUsers" : [/*User*/]
}

```

### Notification

- Image (string)
- Type (string)
- Payload (string)
- TimeStamp (int)
- TimeStampOrder (string)

```json

"notification" : {
    "notification_id" : 1,
    "type" : "PostLikedNotification",
    "payload" : "John Doe liked your post", 
    "timestamp" : 21412134521,
    "timestampOrder" : "214121345211"
}

```

### RootComment

- Kronos (int)
- Content (string)
- User (User)
- Likes (int)
- ChildComments (array[ChildComment])

#### RootComment's Sub-collections

- ChildComments (subcollection of ChildComment)

```json

"rootComment" : {
    "root_comment_id": 1,
    "user": /*User*/,
    "content": "Comment",
    "kronos" : 0,
    "likes": 0
}

```

### ChildComment

- User (User)
- Kronos (int)
- Content (string)
- Likes (int)

```json

"childComment" : {
    "child_comment_id": 1,
    "user": /*User*/,
    "content": "Comment",
    "kronos" : 0,
    "likes": 0,
}
```

### Direct Messages

```json

"chats" : [
    {
        "chat_id": 3523,
        "chatName": "Name of the Chat";
        "users" : [/*User*/],
        "messages" : [
            {
                "message_id": 235233,
                "from" : /*User*/,
                "timeStamp" : 129348768213,
                // caption and post are optional, but at least one is always necessary.
                "caption" : "I love you <3",
                "post" : /*Post*/,
            }
        ],
    }
]

```

#### Local Leaderboard

Top 24. Updated every X hours. The top ten are then saved in the "localLeaderboard" array.

There will exist one for each province and one for the global leaderboard.

```json
"leaderboards" : {
    "gauteng" : [/*User*/],
    "limpopo" : [/*User*/],
    "mpumulanga" : [/*User*/],
    "kzn" : [/*User*/],
    "northWest" : [/*User*/],
    "westCape" : [/*User*/],
    "eastCap" : [/*User*/],
    "northCape" : [/*User*/],
    "freestate" : [/*User*/],
    "global" : [/*User*/],
}

```

### postLike

- User (User)

```json

"postLike" : {
    "postLike_id": 1,
    "user_id": /*User*/,
}

```

### postDislike

- User (User)

```json

"postDislike" : {
    "postDislike_id": 1,
    "user_id": /*User*/,
}

```
## Database UML Diagram

![Database UML](https://user-images.githubusercontent.com/36567914/235590322-9b629e22-85b4-45f4-a712-e7ce8e1f3fdc.png)
