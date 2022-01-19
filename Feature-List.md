Hosted on Heroku

User Auth
> * a user will be able to sign up for an account. Once they sign up, they will be logged in automatically.
> * if the user has an account, they can sign in with the email/username that they signed up with, and their password.
> * attempting to log in with a username/email password combination that does not exist shows an 'invalid user' message.
> * a user will need to be logged in to access the features of this App...if the user is not logged in, the login page will be displayed.
> * demo login feature is available on the login page.
> * users will not be able to create an account with an email/username that an account has previously been created with.

## For all features listed below, the user has to be logged in
1. Puzzles 
> * Puzzles can be searched for, in addition to full CRUD functionality. A user can click on an "own" an instance of a puzzle by indicating with a button. 
> * When a puzzle is created, the user creating automatically "owns" an instance of this puzzle
> * Users can see the puzzles that they own. When they click on a puzzle, they can see owners of this puzzle
2. Puzzle swap requests 
> * Users can initiation (create) a puzzle swap by submitting a form and indicating the user and puzzle they'd like to acquire, as well as the puzzle that they own, which they'd like to give.
> * Every swap made by two mutual users, grants each user one "authority" point - indicating the number of swaps they have successfully done
3. Puzzle reviews
> * Users can create a review for a puzzle, giving it a difficult ranking out of 10 and an optional description of they experience with that puzzle. 
4. Search Functionality
> * Users can search puzzles by city, keyword, piece count, difficulty rating