Pour'd uses the following Redux Store:

## session
- user
  - User information

## drinks
- '1'
  - Drink details
- '2'
  - Drink details
- ...

## currUser
- drinks
  - List of drinks owned by the current user
- reviews
  - List of reviews made by the current user
- friends
  - List of friends of the current user
- pendings
  - List of pending friend requests for the current user

## reviews
- load reviews
  - List of all reviews
- load review by id
  - List of reviews by id
- load review by drink id
  - List of reviews by drink id
- create a review
  - Adds a new review to the drink
- edit a review
  - Update a review that the current user owns
- delete a review
  - Delete a review that the current user owns
