Our project has the following user stories:
## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password)
      * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email/username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/login` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page displaying login, sign up, search bar, etc.
      * So that I can easily log out to keep my information secure.
## Profile

* As a logged in user, I want to be able to view my profile page which displays my recent activity and profile stats.
  * When I'm on the `/users/:id` page:
    * I can view my recent activity.
* As a logged in user, I want to be able to view the drinks I have created.
  * When I'm on the `/users/:id/drinks` page:
    * I can view the drinks I have created.
* As a logged in user, I want to be able to view the reviews I have created. 
  * When I'm on the `/users/:id/reviews` page:
    * I can view the reviews I have posted.

## Drinks

### Create Drinks

* As a logged in user, I want to be able to add a new drink.
  * When I'm on the `/drinks/new` page:
    * I can fill out the new drink form and add a new drink.
      * So that I can share the drink with everyone.
  * When I enter invalid data on the new drink form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries 
      * So that I can try again without needing to refill forms I entered valid data into.

### Viewing Drinks

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent drinks.
  * When I'm on the `/drinks` page:
    * I can view the ten most recently posted drinks.
      * So that I can read and interact with drinks of others.

* As a logged in _or_ logged out user, I want to be able to view a specific drink and its associated ABV, IBU, and description.
  * When I'm on the `/drinks/:id` page:
    * I can view the content of the drink, as well as the associated ABV, IBU, and description.
      * So that I can read and interact with the drinks of others.

### Updating Drinks

* As a logged in user, I want to be able to edit my drinks by clicking an Edit button associated with the drink anywhere that drink appears.
  * When I'm on the `/drinks`, `/drinks/:id`, or `/users/:id/drinks` pages:
    * I can click "Edit" to make permanent changes to drinks I have posted.
      * So that I can fix any errors or make updates to my drinks.
  * When I enter invalid data on the new drink form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries 
      * So that I can try again without needing to refill forms I entered valid data into.

### Deleting Drinks

* As a logged in user, I want to be able to delete my drinks by clicking a Delete button associated with the drink anywhere that drink appears.
  * When I'm on the `/drinks`, `/drinks/:id`, or `/users/:id/drinks` pages:
    * I can click "Delete" to permanently delete a drink I have posted.
      * So that when I no longer want to share a drink, I can easily remove it.

## Reviews

### Creating Reviews

* As a logged in user, I want to be able to add a checkin/review for a drink.
  * When I'm on the `/drinks/:id` page:
    * I can fill out the new checkin form and add a new review.
      * So that I can share the review with everyone.
  * When I enter invalid data on the checkin/review form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries 
      * So that I can try again without needing to refill forms I entered valid data into.

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent reviews for a specific drink.
  * When I'm on the `/drinks/:id` page:
    * I can view the content of the drink, as well as the ten most recently posted reviews.
      * So that I can read and interact with reviews of others.

* As a logged in _or_ logged out user, I want to be able to view a single review for a specific drink.
  * When I'm on the `/reviews/:id` page:
    * I can view the specific review of a drink.
      * So that I can read and interact with the reviews of others.


### Updating Reviews

* As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with the drink anywhere that drink appears.
  * When I'm on the `/drinks/:id`, `/reviews/:id`, or `/users/:id/reviews` pages:
    * I can click "Edit" to make permanent changes to reviews I have posted.
      * So that I can fix any errors or make updates to my reviews.
  * When I enter invalid data on the checkin/review form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries 
      * So that I can try again without needing to refill forms I entered valid data into.

### Deleting Reviews

* As a logged in user, I want to be able to delete my reviews by clicking a Delete button associated with the drink anywhere that drink appears.
  * When I'm on the `/drinks/:id`, `/reviews/:id`, or `/users/:id/reviews` pages:
    * I can click "Delete" to permanently delete a review I have posted.
      * So that when I no longer want to share a review, I can easily remove it.

## Review feed

* As a logged in user, I want to be able to view a list of checkins/reviews.
  * When I'm on the `/home` page:
    * I can view all checkin/review activity.
* As a logged out user, I want to be able to view the landing page.
  * When I'm on the `/home` page:
    * I can view  the sign up, login, demo user buttons along with the logo and description of the app.

## Friendships

### Creating Friends

* As a logged in user, I want to be able to add a friend.
  * When I'm on the `/friends` or `/friends/:id` page:
    * I can add a friend.
      * So that I can share the review with friends.

### Viewing Friends

* As a logged in user, I want to be able to view a list of who my friends are.
  * When I'm on the `/friends` page:
    * I can view the a list of the users I am friends with.
      * So that I can read and interact with my friend list.
* As a logged in user, I want to be able to view a selection of the most recent reviews made by my friends.
  * When I'm on the `/friends/:id` page:
    * I can view my friend's activity.
      * So that I can read and interact with the reviews my friend has posted.

### Updating Friends
* As a logged in user, I want to be able to edit my friend list.
  * When I'm on the `/users/pending` page:
    * I can see a list of pending friend requests and accept or reject the request.

### Deleting Friends

* As a logged in user, I want to be able to delete a friend.
  * When I'm on the `/friends/:id`, or `/users/:id/friends` pages:
    * I can click "Delete" to permanently delete a friend.
      * So that when I no longer want to see a friend's activity, I can easily remove it.
