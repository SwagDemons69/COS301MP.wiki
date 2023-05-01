# User test logs

## Registration
*(Tested - 27/04/2023)*

	Working:
		-Check empty username
		-Check too short username
		-Check max username length
		-Alphanumeric username allowed
		-Special characters in username allowed

		-Check empty email
		-Check email without @

		-Check too short password
		-Check max length password
		-Hide/Unhide password
		-Allow Alphanumeric password
		-Allow special characters in password

		-Switch to login button

	-No apparent issues

## Login
*(Tested - 27/04/2023)*
	
	-Issues : Unable to logout (hence unable to login with auth users)

## Homepage
* (Tested - 28/04/2023) *

	Working:
		-Search button functional
		-Trending posts
			-Open post
			-Comment on post
			-Child comment on comment
			-Like
			-Dislike
		-Vertical Scrolling in mobile phone view

	Issues:
		-Unable to visit user profile from within post
		-Share button non-functional
		-Likes and comment count does not update on homepage after leaving a post
		-Notifications button non-functional
		-Resurrect button non-functional

## Search
*(Tested - 28/04/2023)*

	Working:
		-Search for user by username
		-Search for user by email
		-Search for post by description
		-Open user profile from search bar
			-Following user from profile blip
			-Open messages from profile blip
				-Send messages
	
	Issues:
		-Search for post by tag non-functional
		-Notification button non-functional
		-Back button non-functional
		-No back button from profile blip
		-Unable to open posts from profile blip
		-Posts on profile blip dissappear after Following. Says you need to request to follow to see posts

## Messages
*(Tested - 29/04/2023)*

	Working:
		-Open chat
		-Send messages
		-New chat
			-Search for users
			-Create/open chat from search by clicking on profile img
		
	Issues:
		-Search for chat not working
		-Create new chat '+' button non-functional

## Notifications
*(Tested - 29/04/2023)*

	Working:
		-See Notification
		-Clear Notification

	(unable to test further without logout functionality - no other auth users for interaction)

## Posts
* (Tested - 29/04/2023)*

	Working:
		-Successfully load media from local machine
		-Alphabet, numbers and special characters usable for title and description
		-Check max length for title and description
		-Successfully create post for profile

	Issue:
		-Post information does not clear when leaving the posts page

## Profile
*(Tested - 30/04/2023)*

	Working:
		-View personal posts
		-View following count
		-View posts count
		-View followers count
		-Edit profile button
			-Alphabet, numbers and special characters usable for name, username and bio.
		-Public/Private setting
		-Upload profile photo works
		Username display on profile posts after being set
		-Able to comment and reply on own post
		-Able to like/dislike own post  ????? (unsure whether this is good or not - giving yourself time?)

	Issues:
		-Unable to see who followers/following are
		-Text fields for edit profile do not have any apparent max length