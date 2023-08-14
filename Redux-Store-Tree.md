Pour'd uses the following Redux Store:

## session
- set user
  - Sets the logged in user
- remove user
  - Removes the logged in user

## drinks
- load drinks
  - Gets a list of all drinks
- load drink by id
  - Gets a list of drinks by id
- create a drink
  - Adds a new drink to the list of drinks
- edit a drink
  - Update a drink that the current user owns
- delete a drink
  - Delete a drink that the current user owns

## currUser
- drinks
  - Gets a list of drinks owned by the current user
- reviews
  - Gets a list of reviews made by the current user
- friends
  - Gets a list of friends of the current user
- pendings
  - Gets a list of pending friend requests for the current user

## reviews
- load reviews
  - Gets a list of all reviews
- load review by id
  - Gets a list of reviews by id
- load review by drink id
  - Gets a list of reviews by drink id
- create a review
  - Adds a new review to the drink
- edit a review
  - Update a review that the current user owns
- delete a review
  - Delete a review that the current user owns
