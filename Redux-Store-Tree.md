Pour'd uses the following Redux Store:

# Redux Store Tree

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
- '1'
  - Review details
- '2'
  - Review details
- ...
