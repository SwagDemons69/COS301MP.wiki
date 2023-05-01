# API Endpoints
## Messages:


### Endpoint: `/contacts`
> Get a list of people you have communicated with in the past. 

**Request:**
```json
{
    "user_id": "string"
}
```
**Response:**
```json
{
    "flag": "string" //for error messages
    "contacts": [
        {
            "name": "string",
            "profile_photo": "string",
            "last_message_snippet": "string",
            "last_message_timestamp": "string"
        }
    ]
}
```


### Endpoint: `/chat_history`
>A timeline of all messages recieved from a particular person.(i.e chat) 

**Request:**
```json
{
    "user_id": "string", //sender
    "contact_id": "string" //reciever
}
```
**Response:**
```json
{
    "flag": "string", //for error messages
    "messages": [
        {
            "sender_id": "string",
            "message_type": "string", //image, text, link
            "message_timestamp": "string",
            "content": content//image, text or link
        }
    ]
}
```


### Endpoint: `/send_message`
> Send messages (text, images, links)
> 
**Request:**
```json
{
    "sender_id": "string",
    "receiver_id": "string",
    "message_type": "string", //what type? image, text, link
    "content": content//image, text or link
}
```
**Response:**
```json
{
    "flag": "string", //for error messages
    "message": "string"
}
```

## Post:


### Endpoint: `/post_meme`
> Post a meme
> 
**Request:**
```json
{
    "user_id": "string",
    "meme_content_type": "string", //type is it a photo or video
    "content": "string" //the actual photo or video
}
```
**Response:**
```json
{
    "flag": "string", //for error messages
    "post_id": "string" // return post id
}
```
### Endpoint: `/post_details`
> get the details of a post
> 
**Request:**
```json
{
    "post_id": "string",
}
```
**Response:**
```json
{
    "flag": "string", //for error messages
    "post_type" : "" // returns image or video
    "likes_count" : "integer" // ret
}
```


## Comment:

Comment on a post
### Endpoint: `/comment_meme`
**Request:**
```json
{
    "user_id": "string",
    "post_id": "string",
    "content": "string" //text
}
```
**Response:**
```json
{
    "flag": "string", //for error messages
    "message": "string"
}
```


### Endpoint: `/comment_on_comment`
>Comment on a Comment of a post

**Request:**
```json
{
    "user_id": "string",
    "comment_id": "string",
    "comment_content": "string"
}
```
**Response:**
```json
{
    "flag": "string", //for error messages
    "message": "string"
}
```

## Like:
>like a post
>
### Endpoint: `/like_post_comment`
**Request:**
```json
{
    "user_id": "string",
    "post_id": "string"
}
```
**Response:**
```json
{
    "flag": "string", //for error messages
    "message": "string"
}
```
### Endpoint: `/like_post`
**Request:**
```json
{
    ""
    "user_id": "string",
    "post_id": "string"
}
```
**Response:**
```json
{
    "flag": "string", //for error messages
    "message": "string"
}
```

## Home page


### Endpoint: `/recommendations`
**Request:**
```json
{
    "user_id": "string"
}
```
**Response:**
```json
{
    "flag": "string", //for error messages
    "recommended_posts": [
        {
        "post_id": "string",
        "post_content": "string",
        "post_image": "string"
        }
    ]
}
```
### Endpoint: `/following_activity`
> Get post activity of following

**Request:**
```json
{
    "user_id": "string"
}
```
**Response:**
```json
{
    "flag": "string", //for error messages
    "following_activity": [
        {
        "user_id": "string",
        "post_id": "string",
        "post_content": "string",
        "post_image": "string",
        "like_count": "integer",
        "comment_count": "integer"
        }
    ]
}
```
### Endpoint: `/trending`
>get a list of posts that are trending
Request:
```json
{
    "trend_filter": "string"
}
```
Response:
```json
{
    "flag": "string", //for error messages
    "trending_posts": [post_id]
}
```

## Search:
### Endpoint: `/search`
>Search for people, posts

**Request:**
```json
{
    "search_query": "string"
}
```
**Response:**
```json
{
    "flag": "string", //for error messages
    "users": [
        {
           "name" : "tempName",
            "bio" : "tempBio",
            "profilePic" : "tempProfilePic"
        }
    ]
    "posts:" : [
        {
            "content" : "string";
            "caption" : "string";
        }
    ]
}
```

## Profile:

### Endpoint: `/user_profile`
**Request:**
```json
{
    "profile_user_id": "string",
    "viewer_user_id": "string" //needed if a person is blocked
}
```
**Response:**
```json
{
    "flag" : "string", //for error messages, when a user tries view a profile of someone who's blocked them 
    "user_profile": {
    "user_id": "string",
    "time_of_expiry" : "integer",    
    "non_public" : "string", //true or false
    "user_name" : "string",
    "name_and_surname" : "string", // name and surname concatenated in the backend
    "user_profile_photo": "string",
    "user_bio" : "string",
    "passwordHash" : "string",
    "province" : "string",
    "following_count": "integer",
    "follower_count": "integer",
    "followers" : [user_id],
    "following" : [user_id],
    "blocked_users" : [user_id],
    "post_count": "integer",
    "posts" : [post_id],
    "likes_for_day": "integer",
    "comments_for_day": "integer",
    "dislikes_for_day": "integer",
    "notfications" : [notification_id]    
    }
}
```

### Endpoint: `/edit_profile`
> Edit Profile data
> 
**Request:**
```json
{
    "user_id": "string", //required
    "profile_photo": "string",
    "name": "string",
    "username" : "string",
    "bio" : "string"
}
```
**Response:**
```json
{
    "flag": "string", //for error messages
    "message": "string"
}
```

## Notifications:
>Get a list of notifications for a particular user
>
### Endpoint: `/user_notifications`
**Request:**
```json
{
    "user_id": "string"
}
```
**Response:**
```json
{
"flag": "string", //for error messages
"notifications": [
        {
            "notification_id": "string",
            "notification_type": "string",
            "notification_content": "string",
            "notification_time": "string",
            "is_read": "boolean"
        }
    ]
}
```