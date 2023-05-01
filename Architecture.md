# Architectural Patterns

The following are the architectural patterns used in each [functional requirement](https://github.com/SwagDemons69/COS301MP/wiki/Functional-Requirements-and-Use-Case-Diagram):

## **Profile page:** 
*Model-View-Controller (MVC) pattern* is used to separate the user interface logic from the business logic of the profile page. The *Command Layer* is used to handle profile updates, and the *Query Layer* is used to retrieve profile information.

## **Home page:**
The *Command Layer* is used to handle time-related and message activities for posts shown on the feed, and the *Query Layer* is used to retrieve posts, suggested posts, and suggested accounts to follow. The *CQRS pattern* is used to separate write operations from read operations.

## **Post creation page:** 
The *Command Layer* is used to handle post creation, including uploading content and adding metadata. The *Query Layer* is used to retrieve the total time gained/lost for the post. The *CQRS pattern* is used to separate write operations from read operations.

## **Messaging page:** 
The *Command Layer* is used to handle message creation, and the *Query Layer* is used to retrieve message history. The *CQRS pattern* is used to separate write operations from read operations.

## **Individual post page**:
The *Command Layer* is used to handle like/dislike post and comment, and the *Query Layer* is used to retrieve post information. The *CQRS pattern* is used to separate write operations from read operations.

## **Login/Signup page:**
 *Model-View-Controller (MVC) pattern* is used to separate the user interface logic from the business logic of the login/signup page. The *Command Layer* is used to handle user authentication and registration, and the *Query Layer* is used to retrieve user information.

In summary, the proposed software architecture is a *CQRS-based design pattern* that separates read and write operations. The architecture includes a frontend layer, a backend layer with a *Command Layer* for write operations and a *Query Layer* for read operations, and a *Data Layer* for data persistence. The architectural patterns used in each functional requirement include *MVC* and *CQRS*.