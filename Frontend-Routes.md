Pour'd has the following frontend routes:
{
"/": [
[
"GET"
],
"\n    This route will direct to the public directory in our\n    react builds in the production environment for favicon\n    or index.html requests\n    "
],
"/<path:path>": [
[
"GET"
],
"\n    This route will direct to the public directory in our\n    react builds in the production environment for favicon\n    or index.html requests\n    "
],
"/api/auth/": [
[
"GET"
],
"\n    Authenticates a user.\n    "
],
"/api/auth/login": [
[
"POST"
],
"\n    Logs a user in\n    "
],
"/api/auth/logout": [
[
"GET"
],
"\n    Logs a user out\n    "
],
"/api/auth/signup": [
[
"POST"
],
"\n    Creates a new user and logs them in\n    "
],
"/api/auth/unauthorized": [
[
"GET"
],
"\n    Returns unauthorized JSON when flask-login authentication fails\n    "
],
"/api/currentUser/drinks": [
[
"GET"
],
"\n    Logged in users can view the drinks they have created.\n    "
],
"/api/currentUser/friend-activity": [
[
"GET"
],
"\n    A logged in user can view their friend's activity.\n    "
],
"/api/currentUser/friends": [
[
"GET"
],
"\n    A logged in user can view all friends.\n    "
],
"/api/currentUser/pending": [
[
"GET"
],
"\n    A logged in user can view pending friend request to accept/reject.\n    "
],
"/api/currentUser/reviews": [
[
"GET"
],
"\n    Logged in users can view the reviews they have created.\n    "
],
"/api/currentUser/session": [
[
"GET"
],
"\n    Get the current user that is logged in.\n    "
],
"/api/docs": [
[
"GET"
],
"\n    Returns all API routes and their doc strings\n    "
],
"/api/drinks/": [
[
"POST"
],
"\n    CREATE A NEW DRINK\n    "
],
"/api/drinks/<int:id>": [
[
"DELETE"
],
"\n    DELETE A DRINK\n    "
],
"/api/drinks/<int:id>/reviews": [
[
"POST"
],
"\n    A logged in user can create a checkin/review for a drink.\n    "
],
"/api/friend/accept/<int:targetId>": [
[
"PUT"
],
"\n    A logged-in user can accept a friend request.\n    "
],
"/api/friend/reject/<int:targetId>": [
[
"DELETE"
],
"\n    A logged-in user can reject a friend request.\n    "
],
"/api/friend/remove/<int:targetId>": [
[
"DELETE"
],
"\n    A logged-in user can delete a friend.\n    "
],
"/api/friend/request/<int:targetId>": [
[
"POST"
],
"\n    A logged-in user can add a friend.\n    "
],
"/api/reviews/": [
[
"GET"
],
"\n    Users can read a list of checkins/reviews.\n    "
],
"/api/reviews/<int:id>": [
[
"DELETE"
],
"\n    A logged in user can delete one of their own reviews, removing it from the list of visible reviews without causing a refresh/redirect.\n    "
],
"/api/users/": [
[
"GET"
],
"\n    Query for all users and returns them in a list of user dictionaries\n    "
],
"/api/users/<int:id>": [
[
"GET"
],
"\n    Query for a user by id and returns that user in a dictionary\n    "
]
}