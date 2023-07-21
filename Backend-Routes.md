# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Checkins / reviews - CRUD
* A logged in user can create a checkin/review for a drink.
* Users can read a checkin/review for a drink.
* A logged in user can update one of their own reviews.
* A logged in user can delete one of their own reviews, removing it from the list of visible reviews without causing a refresh/redirect.

  * `POST /api/drinks/:id/reviews`
  * `GET /api/drinks/:id/reviews`
  * `PUT /api/reviews/:id`
  * `DELETE /api/reviews/:id`


## FauxLikes

* A logged in user can FauxLike or FauxUnlike a FauxTweet or FauxComment with visible confirmation without causing a refresh/redirect.

  * `POST /api/fauxtweets/:id/likes`
  * `POST /api/fauxcomments/:id/likes`
  * `DELETE /api/fauxtweets/:id/likes`
  * `DELETE /api/fauxcomments/:id/likes`

## Authentication
* Users can sign up, log in, and log out.
* Users can use a demo log in to try the site.
* Users can't use certain features without logging in.
* Logged out users are directed to a page displaying login, sign up, search bar, etc.

## Drinks - CRUD
* Logged in users can create a drink with ABV, IBU, and description.
* Users can read a specific drink's information.
* Users can view all drinks.
* Logged in users can update a drink if they own it.
* Logged in users can delete a drink if they own it.


## Review feed
* Users can read a list of checkins/reviews.


## Profile
* Users can view their profile page which displays their recent activity and profile stats.
* Users can view the drinks they have created.
* Users can view the reviews they have created. 
