# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Authentication
* Users can sign up.
  * `POST /api/users`
* Users can log in.
  * `POST /api/session`

## Profile
_* Logged in users can view their profile page which displays their recent activity and profile stats._
* Get the current user that is logged in.
  * `GET /api/currentUser/session`
* Logged in users can view the drinks they have created.
  * `GET /api/currentUser/drinks`
* Logged in users can view the reviews they have created. 
  * `GET /api/currentUser/reviews`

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
* A logged in user can create a checkin/review for a drink.
  * `POST /api/drinks/<int:id>/reviews`
* Users can read a checkin/review for a drink.
  * `GET /api/drinks/<int:id>/reviews/<int:id>`
* A logged in user can update one of their own reviews.
  * `PUT /api/reviews/<int:id>`
* A logged in user can delete one of their own reviews, removing it from the list of visible reviews without causing a refresh/redirect.
  * `DELETE /api/reviews/<int:id>`
* A logged in user can read a list of checkins/reviews.
  * `GET /api/home`

## Bonus: Friendships
* A logged in user can view pending friend requests.
  * `GET /api/currentUser/pending`
* A logged in user can add a friend.
  * `POST /api/friend/request/targetId`
* A logged in user can accept a friend request.
  * `POST /api/friend/accept/targetId`
* A logged in user can reject a friend request.
  * `POST /api/friend/reject/targetId`
* A logged in user can delete a friend.
  * `DELETE /api/friend/remove/targetId`
* A logged in user can view their friend's activity.
  * `GET /api/currentUser/friend-activity`