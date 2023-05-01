# Business Analysis

Business considerations were taken into account by analyzing the various stakeholders that will have an influence on the Twenty4 application, in particular, the users. Most social media platforms already allow this as they gamify the most valuable human asset, attention. But what is the unit of attention? The unit of attention is time, and using this as a currency to strictly define the gamification aspect of the application was deemed as a core feature.  

We started by naming the units of the currency. Kronos is the Greek titan of time, and so it seemed apt to call the currency Kronos. Furthermore, we analyzed each possible interaction users typically have on a social media app. In response to this, we drafted table 1, shown below. The next paragraph will expand specifically on how limits were enforced for Gain Time actions and Lose Time actions within the table, with specific reference to how this relates to the value of the application.

## Table 1
| Action                    | Gain Time | Lose Time | Neutral | Limit per day |
|---------------------------|-----------|-----------|---------|---------------|
| Likes given               |           |           | x       | 10            |
| Likes received            | x         |           |         | Unlimited     |
| Comments                  |           |           | x       | Unlimited     |
| Comment-likes given       |           |           | x       | 10            |
| Comment-likes received    | x         |           |         | Unlimited     |
| Sharing posts inside app  |           |           | x       |               |
| Sharing posts outside app |           |           | x       |               |
| Views                     |           |           | x       |               |
| Follow/Unfollow           |           |           | x       |               |
| Dislike                   |           | x         |         | 10            |
| Viewing Profile           |           |           | x       |               |
| Tag                       |           |           | x       |               |
| Posting                   |           |           | x       |               |


Now with our currency's interactions established, a question came to mind, how would one regulate time? We had to consider the likelihood of Gain Time event spamming, i.e. “like” spamming, where users simply spam like a certain user or group of users’ posts and comments to create a secluded Kronos “farming” community. To mitigate this and increase the value of a “like”, we implemented daily limits. This is related to the application’s name, as there are only 24 hours every day. We ended up deciding that each like event, be it comment or post like, incurred a time gain of 2 hours, and each dislike event incurred a time loss of 24 minutes.

These decisions related to the amount of time the user was given at the start of the application. All users were given 350 hours of time to start with, and to keep the gamification aspect relevant we wanted there to be an element of urgency accompanied to this. Thus, we made Kronos tick down regardless of whether the user is on the application or not.

Furthermore, we did not want the application to be too daunting for the user, which implied that your amount of time gain or loss should be neutral with a moderate amount of user to user interaction. We implemented this by setting the gain time (green) events to 2 hours. Should the user gain 25 likes over a two week period, which translates to 1.79 likes per day, his total Kronos would not have changed.

We also believe that enforcing limits increases the value of the currency. The belief is that users would not just post anything as they know their content needs to be of value, creating a community of high quality content that is “worth your time”.

Our last consideration was whether there needed to be some form of user regulation, and whether this should be enforced by moderators or by the user community itself. We concluded that it would be best to allow the community to moderate itself. This moderation was implemented by the dislike system. We hope that the psychological effect of receiving dislikes will create a positive feedback loop, where the user becomes aware of posts that are either not up to standard or not acceptable within general social norms.

Posts that incur dislikes will receive a time penalty of 24 minutes. We specifically chose this time because it is one fifth of the amount of time gained by a post like. The difference between the dislike/like time penalties/gains was implemented to keep an overall positive impression of the application, whilst allowing for user moderation to still occur.

Twenty4 specifically gamifies the overarching success factor governing all social media applications, the amount of time your attention is drawn to it. Thus, we believe that Twenty4 will have a strong presence in the social media industry. 
