Welcome to the Bruce-s-60th wiki!

# User
As a user of Bruce's 60th you will not be required to create an account to view information and media but to post pictures or to participate in the chat room you will need to create an account. Creating an account will also help us get an accurate RSVP list along with you contact information.

# Sign-up
As an unregistered user I would like to be able to create a new account for the website via a sign up form.

Route "/signup"
- The sign up form should ask me for my first and last name along with my email, password and optional phone number.
- The form should display proper validation errors when input data is not formatted correctly
- Proper completion of a form should redirect me to a home page

# Login
As a user with an existing account I would like to be able to login via a login form.

Route "/login"
- The login form should ask me for my email and password
- Upon successful competition I should be redirected to the home page
- Otherwise I should be shown validators that match the errors

# Home
The home page will have an RSVP list, links and information about the venue and artists playing. There will also be a tab for lodging options close by.

# Pictures
As a logged in user, I would like to be able to add pictures of memories with Bruce.

Routes "/pictures" "/pictures/:id" "/pictures/:id/delete"
- An picture should be able to be deleted.

# Chat
As a logged in user I would like to be able to chat with other user to coordinate plans and discuss the details.

- A chat should be able to be edited and deleted by the user who sent the chat