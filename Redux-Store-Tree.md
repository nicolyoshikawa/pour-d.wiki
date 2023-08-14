Pour'd uses the following Redux Store:

{
  session: {
    user: {
      // User information
    }
  },
  drinks: {
    '1': {
      // Drink details
    },
    // Other drinks
  },
  currUser: {
    drinks: [
      // List of drinks owned by the current user
    ],
    reviews: [
      // List of reviews made by the current user
    ],
    friends: [
      // List of friends of the current user
    ],
    pendings: [
      // List of pending friend requests for the current user
    ]
  },
  reviews: {
    '1': {
      // Review details
    },
    // Other reviews
  }
}
