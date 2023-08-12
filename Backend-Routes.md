# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Authentication
* Users can sign up.
  * `POST /api/auth/signup`
* Users can log in.
  * `POST /api/auth/login`
* Users can log out.
  * `POST /api/auth/logout`

## Profile
* Get the current user that is logged in.
  * `GET /api/currentUser/session`
* Logged in users can view the drinks they have created.
  * `GET /api/currentUser/drinks`
* Logged in users can view the reviews they have created. 
  * `GET /api/currentUser/reviews`
* Logged in users can view the friends they have. 
  * `GET /api/currentUser/friends`

## Drinks - CRUD
* Users can view all drinks.
  * `GET /api/drinks`
* Users can read a specific drink's information.
  * `GET /api/drinks/<int:id>`
* Logged in users can create a drink with ABV, IBU, description, and image.
  * `POST /api/drinks`
* Logged in users can update a drink if they own it.
  * `PUT /api/drinks/<int:id>`
* Logged in users can delete a drink if they own it.
  * `DELETE /api/drinks/<int:id>`

## Checkins / reviews - CRUD
* User can read a list of checkins/reviews.
  * `GET /api/reviews`
* Users can read a checkin/reviews for a drink.
  * `GET /api/reviews/<int:id>`
* Users can read all checkin/reviews for a drink.
  * `GET /api/drinks/<int:id>/reviews`
* A logged in user can create a checkin/review for a drink.
  * `POST /api/drinks/<int:id>/reviews`
* A logged in user can update one of their own reviews.
  * `PUT /api/reviews/<int:id>`
* A logged in user can delete one of their own reviews, removing it from the list of visible reviews without causing a refresh/redirect.
  * `DELETE /api/reviews/<int:id>`

## Friendships
* A logged in user can view pending friend request to accept/reject.
  * `GET /api/currentUser/pending`
* A logged in user can view their friend's activity.
  * `GET /api/currentUser/friend-activity`
* A logged in user can add a friend.
  * `POST /api/friend/request/targetId`
* A logged in user can accept a friend request.
  * `PUT /api/friend/accept/targetId`
* A logged in user can reject a friend request.
  * `DELETE /api/friend/reject/targetId`
* A logged in user can delete a friend.
  * `DELETE /api/friend/remove/targetId`