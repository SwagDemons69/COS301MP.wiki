# Functional Requirements
The application will be used in the form of a mobile app consisting of multiple pages. Thus, it is best to showcase each functional requirement categorized by page.
## Page Outline
These are ordered in completion priority.
* Profile
* Home
* Post creation
* Notifications Screen
* Messages (To message privately)
* Individual Post
* Login/Signup

Bold - On the navbar

## Profile
From this page, users will be able to view their profile. This includes:
* Navigate to all other screens in bold in the page outline via the navigation bar
* See how much time is left before deactivation of their account (i.e. how much Kronos they have left)
* Posts they have posted
* Upon clicking on a post the user will see the stats of that post, which stats include
   * Total time gained/lost from the post
   * Comments
   * Comment-likes.
* See their stats concerning
   * How many people they are Following
   * How many followers one has
   * Number of posts a user has posted
* Edit their profile, which includes
   * Profile picture changes
   * Bio changes
   * Username changes
   * Name changes
   * Public or Private profile
## Home
From this page users will be able to interact with content. This includes:
* Navigate to all other screens in bold in the page outline via the navbar
* Scroll through a feed that consists of
* Users whom they are following’s posts
* Suggested posts from other accounts that are public
* Suggested accounts to follow
* Search for
   * Other users
   * Posts that fall within a certain category(ies)
* Be able to partake in time-related and message activities for posts shown on the feed, such as:
   * Liking posts
   * Commenting on posts
   * Liking comments on posts
* Dislike posts
* A place showing all deactivated accounts due to inactivity (i.e. running out of time)

## Post creation 
On this page, users will be able to create posts. This includes:
* Navigate to all other screens in bold in the page outline via the navbar
* Uploading content which could be a
   * Photo
   * Video up to 1 minute in length.
   * Optional metadata added to the content, which includes
      * Categories (up to 3)
      * A caption.
      * Tagged users.
* Viewing of stats (total time gained/lost for post) can be set to publicly viewable or not.
## Messaging
On this page users will be able to message other users. They will only be able to message mutual followers (a person whom the user follows and is followed back by). This includes:
* Navigate to all other screens in bold in the page outline via the navbar
* Being able to search through followers to message
* Starting chats with these individuals. This includes.
   * Text messaging
   * Being able to browse through previous chats(ordered chronologically).

## Individual Post
This page shows the user's specific post and allows one to:
* Comment
* Like comments
* Browse through old comments
* Like the post		
* Dislike the post
* Depending on public/private view, total time gained/lost for the specific post
## Login/Signup
On this page, one will be able to sign up as a user and login to your profile. The functionality includes
* Entering your username/email address
  * Then be able to sign up (depending on user history).
  * Or login (depending on user history).


# Use-case diagram
Below is the use case diagram that was drafted for the functional requirements above. This served as our roadmap for developing the application.
![image](https://user-images.githubusercontent.com/36567914/235455568-8a5fa6bd-1da0-4b63-81c8-fceca4245458.png)
