# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Authentication
* Users can sign up.
  * `POST /api/users`
* Users can log in.
  * `POST /api/session`

## Profile
_* Users can view their profile page which displays their recent activity and profile stats._
* Get the current user that is logged in.
  * `GET /api/session/currentUser`
* Users can view the drinks they have created.
  * `GET /api/drinks/currentUser`
* Users can view the reviews they have created. 
  * `GET /api/reviews/currentUser`

## Drinks - CRUD
* Users can view all drinks.
  * `POST /api/drinks`
* Users can read a specific drink's information.
  * `GET /api/drinks/<int:id>`
* Logged in users can create a drink with ABV, IBU, and description.
  * `POST /api/drinks`
* Logged in users can update a drink if they own it.
  * `PUT /api/drinks/<int:id>`
* Logged in users can delete a drink if they own it.
  * `DELETE /api/drinks/<int:id>`
## Add an Image to a Drink based on the Drink's id
* A logged in user can add an image to a specific drink if they own it.
  * `POST /api/drinks/<int:id>/images`

## Checkins / reviews - CRUD
* A logged in user can create a checkin/review for a drink.
  * `POST /api/drinks/<int:id>/reviews`
* Users can read a checkin/review for a drink.
  * `GET /api/drinks/<int:id>/reviews`
* A logged in user can update one of their own reviews.
  * `PUT /api/reviews/<int:id>`
* A logged in user can delete one of their own reviews, removing it from the list of visible reviews without causing a refresh/redirect.
  * `DELETE /api/reviews/<int:id>`

## Add an Image to a Review based on the Review's id
* A logged in user can add an image to a checkin/review for a drink.
  * `POST /api/reviews/<int:id>/images`

## Review feed
* Users can read a list of checkins/reviews.

