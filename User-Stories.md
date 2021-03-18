# Sign Up
As a user without a profile, I want to be able to create an account via a form, so that I can have full access to the website.

## Questions

### How does a user create an account?
* User will enter a username, email address, and password to create an account

### Will we confirm their password when they sign up?
* User will need to re-enter their password in a "confirm password" field

### What routes should we use for account creation?
- Sign up route will be "/SignUp"

### Where should the user be redirected after account creation?
- User will be redirected to the the home page at "/feed"

### Will we allow OAuth authentication via a third party?
- Not yet -- maybe in a future story

### What happens if the username already exists in the database?
- Display the message "Username is already in use. Please try again."

### What happens if the email address already exists in the database?
- Display the message "Email address is already in use. Please try again."

### Should this story include allowing a user to reset their password?
- Not yet -- maybe in a future story

### Should logging in use session-based or use token-based authentication?
- We will use token-based auth for now

## Acceptance Criteria
### Given that I'm a new user and
* When I'm on the /SignUp route
* Then there will be a create account form with a username, email and password field and a "Sign Up" button to submit the form.

### When I try to fill out the form with a duplicate username and press Enter or press the "Sign Up" button
* Then at the top of the form, I will see a red message displaying "Username is already in use. Please try again."

### When I try to fill out the form with a duplicate email and press Enter or press the "Sign Up" button
* Then at the top of the form, I will see a red message displaying "Email is already in use. Please try again."

### When I try to fill out the form with a valid username, email, and password and press Enter or press the "Sign Up" button
* Then I will be redirected to the feed at "/feed"

### Given that I am a logged-in new user
* When I refresh the feed at the /feed route
* Then I will still be logged in

### Given that I am a logged-out new user
* When I try to navigate to the feed at the /feed route
* Then I will be redirected to the /login route



# Log In
As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information and view photos of dogs.

## Questions
### Will the user enter a username or an email address to login?
* User will login via email and password

### What routes should we use for login?
* User will login via /login route

### Where should the user be redirected after login?
* User will be redirected to the "/feed" page

### Will we allow OAuth authentication via a third party?
Not yet -- maybe in a future story

### What happens if the user doesn't exist yet?
* Display the message Invalid Login :( please try again.

### What happens if the user enters the wrong password?
* Display the message Invalid Login :( please try again.

### Should this story include allowing a user to reset their password?
* Not yet -- maybe in a future story

### Should logging in use session-based or use token-based authentication?
* We will use token-based auth for now

## Acceptance Criteria
### Given that I'm a logged-out user and
* When I'm on the /login route
* Then there will be a login form with an email and password field and a "Login" button to submit the form.

### When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
* Then at the top of the form, I will see a red message Invalid Login :( please try again.

### When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
* Then at the top of the form, I will see a red message Invalid Login :( please try again.

### When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
* Then I will be redirected to the homepage at the /feed route.

### Given that I am a logged-in user
* When I refresh the feed at the /feed route
* Then I will still be logged in

### Given that I am a logged-out user
* When I try to navigate to the feed at the /feed route
* Then I will be redirected to the /login route



# Demo User
As a first-time user who just wants to demo Fetch, I want to be able to try out the site with a demo user login via a single button click on the login page, so that I can access Fetch without having to go through the trouble of creating a new account.
## Questions
### Will the user be able to have access the site without creating an account?
* Users can click on demo login button to access site without creating an account.
### Will the demo user have all functionality of a normal, logged in user?
* Users will be able to interact with the site as a normal, logged in user would.

## Acceptance Criteria
### Given that I am a user without an account and want to access Fetch
* When I am redirected to the login page
* Then I will be able to click on the "Demo User" button to access the site without creating an account.
### Given that I am a demo user and have logged in as a demo user
* When I try to do everything that a normal user can do
* Then I will be able to complete those actions.



# Logout
As a logged-in user, I want to logout via a button on the navigation bar, so that I can hide my account information to the rest of the users on this device.
## Questions
### Will users be able to log out anywhere on the site?
* Users will be able to logout along any route via a button in the navigation bar.
### How will the user be able to logout successfully?
* Users will be have the ability to click on a button in the navigation bar to successfully log out.
### Where will the user be redirected after they have logged out?
* Users will be redirected to the splash page on the "/" route 

## Acceptance Criteria
### Given that I am a logged-in user and 
* When I am on any route and want to log out of my account 
* Then there will be a navigation bar with a log out button
### When I click on the logout button
* Then I will be redirected to the "/login" route and successfully logged out of my account.



# See Followed User Posts
As a logged-in user, I want to be able to see the most recent 30 the posts and their user likes in a feed from the users I follow on the the /feed route, so that I can see all dogs on Fetch and how other users have liked and commented on them with the option to load more after I reach 30 images.

# See All User Posts
As a logged in user, I want to be able to search by hashtag and view all photos that match that query regardless of if I follow the account or not.


### If a user is not already at the "/feed" route, how would they see all followed user posts?
* User would click on "HOME" button or the logo in nav bar to redirect to "/feed" (home page).

### How are all of the posts presented to the user?
* The photos at the "/feed" route will be presented in a endless scroll.



# View User Profile
As a logged-in user, I want to be able to view my customized profile information, so that I can see all photos that I have posted, their likes and comments.

## Questions
### Where can a user go to view their profile information from any path?
* Users can click on a "My Account" button in the nav bar on any page and be redirected to "/account/:id"



# Edit User Posts
As a logged-in user, I want to be able to delete my photos and upload photos.

## Questions
### How does a user add photos to their profile?
* Users can click an add photos button from within their profile.

### How does a user delete photos from their profile?
* Users, while on their profile page, can click on the image that they want to edit where they can click on a delete button.



## Questions
### How would a user give a like to a post?
* Users would click on a heart icon beneath the photo.

### How would a user comment on a post?
* Users would click on a chat bubble icon beneath the photo.


# View Likes Given and Comments
As logged-in user, I want to be able to see the overall likes and comments on a given post.

## Questions
### How would a user view a the number of likes on a photo?
* Beneath the photo we will show a total likes amount.  

### How would a user view who liked their post?
* A user can click on the likes to bring up a list of users who liked the post. 

### How would a user view the comments on a post?
* Beneath the photo a user would click the comment button to be directed to a comments page for the post.


# Edit/Delete Like / Comment
As a logged-in user, I want to be able to remove my like from a photo and remove my comment.

## Questions
### How would a user delete their like?
* The user could click the heart like button and it would remove their like if it is currently liked.

### How would a user delete their comment?
* When the user hovers over their comment an icon will show giving them access to delete their comment.



# Add a Post Comment
As a logged-in user that viewing a post, I want to be able to add a comment, so that I can share my thoughts and opinions on the post.

## Question
### How would a user create a comment?
* Users can add their comment into a text box on the post, and click on the "add comment" button to have their comment posted.

# Follow another user
As a logged-in user I want to be able to follow others users whos content I like.

## Question
### How would a user follow another user?
* Users would be able to click on a "follow" button on a users profile to follow that user.
* Users can search for another user they would like to follow and click the "follow" button on their page.

