# API and Interfaces
The interfaces and APIs used throughout the project are listed beneath. Refer to the database design for further insights.

## APIs
### Blip:
```shell=
like-post:
    request: {
        liker_id: string;
        post: string;
        poster_id: string;
    }
    
    response: {
        likes: number;
    }
    
dislike-post:
    request: {
        liker_id: string;
        post: string;
        poster_id: string
    }
    
    response: {
        likes: number;
    }

addRootComment:
    request: {
        user_id: 
        post_id: string;
        comment: RootComment;
    }
    
    response: {
        post_comments: RootComment[];
    }
    
addChildComment:
    request: {
        user_id: string;
        post_id: string;
        root_comment_id: string;
        comment: ChildComment;
    }
    
    response: {
        post_comments: RootCommet[];
    }
```

The blip component is used to display the posted image and its meta-data once the image itself is clicked.

### Chats:
```shell=
getChatMessages:
    request: {
        sender: string;
        receiver: string;
    }
    
    response: {
        messages: ChatMessage[];
    }
    
sendChatMessages:
    request: {
        sender: string;
        receiver: string;
        chat: ChatMessage;
    }
    
    response: {
        messages: ChatMessages;
    } 
```

The chat component utilises the chat API to retrieves all the current chats of the current user and displays them on the chats page. The component also utilises the API to send and receive the messages.

### Dashboard
```shell=
GetRecommendedPosts:
    request: {
        users: string[] | null | undefined;
    }
    
    response: {
        posts: PostHeader[];
    }
    
GetTrendingPosts:
    request: {
        cutOffTime: number;
    }
    
    response: {
        posts: PostHeader[];
    }
    
GetBlipContent:
    request: {
        user: string;
        post: string;
    }
    
    response: {
        username: string;
        imageURL: string;
        likes: post_like[];
        comments: RootComment[];
    }
```

### Search
```shell=
search:
    request: {
        query: string;
    }
    
    response: {
        profiles: User[];
        posts: Post[];
    }
```
This API is used to collect the relevant post data that will be used to present both Trending and Recommended data as well as the data that will be used by the blip to present the selected post.

### Messages
```shell=
headers:
    request: {
        user: string;
    }
    
    response: {
        chats: ChatHeader[];
    }
```
The messages API is used to get data on the last message received/sent depending on the case.

### Notifications
```shell=
sendNotification:
    request: {
        userId: string;
        notification: notification;
    }
    
    response: {
        success: boolean
    }
    
getNotifications:
    request: {
        userId: string
    }
    
    response: {
        notifications: notification[];
    }
```

This API is used to both send and receive notifications when certain actions are performed either by or to the user.

### Post
```shell=
UploadPostToCloudStorage:
    request: {
        file: string;
        fileName;
    }
    
    response: {
        pathToImage: string;
    }
    
UploadPostToFirestore:
    request: {
        post: post
    }
    
    response: {
        status: string;
    }
```

This API is used to upload new images with their relevant data to the database.

### Profile
```shell=
getPosts:
    request: {
        user: string
    }
    
    response: {
        posts: post[]
    }
    
EditProfile:
    request: {
        user_id : string;
        profile : edit_profile;
    }
    
    response: {
        profile: user_profile
    }
    
UploadProfilePhotoToCloudStorage:
    request: {
        file: string;
        fileName: string;
    }
    
    response: {
        pathToImage: string;
    }
```

### Other-Profiles
```shell=
addFollower:
    request: {
        requester: user_profile;
        requestee: user_profile;
    }
    
    response: {
        followingCount: number;
        followerCount: number;
    }
    
getProfileStats:
    request: {
        user: string;
    }
    
    response: {
        followers: string[];
        following: string[];
        followRequests: user[];
    }
```

## Interfaces
```shell=
RootComment: {
    root_comment_id: string;
    created_by: string;
    created_by_username: string;
    content: string; 
    kronos: number;
    likes: number;
    comments: ChildComment[];
}

ChatMessages: {
    recipient: string;
    messages: ChatMessage[];
}

PostHeader: {
    post: postData
    user: userData
    timeStamp: number
    postData: post
}

postData: {
    title: string;
    content: string;
    desc: string; 
    likes: number;
    shares: number;
    comments: number;
}

userData: {
    user_id: string;
    username: string;
    image: string;
}

ChatHeader:{
    user_id: string;
    username: string;
    picture: string;
    lastMessage;
}

notification:{
    notification_id : string;
    image : string;
    type : string;
    payload: string;
    timestamp : Timestamp;
    timeStampOrder: string;
}

post:{
    post_id: string;
    user_id: string;
    title: string;
    content: string;
    desc: string;
    likes: number;
    timeStamp: number;
    shares: number;
    comments: number;
    tags: string[];
    taggedUsers: string[];
}

user_profile:{
    user_id : string;
    timeOfExpiry: number;
    notPublic : string;
    username : string;
    name : string | null | undefined;
    profilePicturePath : string;
    bio : string | null | undefined;
    email : string;
    password : string;
    province : string | null | undefined;
    likesLeft : number | null | undefined;
    dislikesLeft : number | null | undefined;
    commentLikesLeft : number | null | undefined;
    followers :  number;
    following : number;
    posts : number;
    blocked : number;
    notifications : string[] | null | undefined;
}

edit_profile:{
    notPublic : string;
    name : string | null;
    username : string;
    profilePicturePath : string;
    bio : string | null | undefined;
    province : string | null | undefined;
}

user:{
    user: string;
    image: string;
}

User:{
    user: user_profile;
    posts: post[];
}

Post:{
    post: post;
    posted_by: string;
}
```

