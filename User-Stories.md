## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/register` page:
    * I would like to be able to enter my email, username, date of birth and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/register` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the login page.
      * So that I can easily log out to keep my information secure.


## Servers

### Creating Servers

* As a logged in user, I want to be able to create new Server when I click a green "+" button on the left side of the screen.
  * When I'm on the new server modal/form:
    * I can write the server name. 
    * I can upload an icon/image for the server (bonus)
    * I am the moderator of the server I create by default, and a membership to the new server is created for me automatically
    * A "General" channel is created by default
    * Process/form done via modal


### Viewing Servers

* As a logged in user, I want to be able to view a Server that I have a membership with, including all of its Channels.
  * When I'm on the `/channels/:serverId/:channelId` page:
    * I can view the Channels of the server, defaulting to the oldest one.
      * So that I can post new comments on the server's channels.

### Updating Servers

* As a logged in user, I want to be able to edit my Server by clicking an Edit button.
  * When I am on the `/server/:serverId/edit` page:
    * I can change the server name
    * I can change the server icon/image (bonus)


### Deleting Server

* As a logged in user, I want to be able to delete my Server by clicking a Delete button on the `/server/:serverId/edit` page.


## Server memberships

### Viewing memberships

* As a logged in user, I want to be able to view all of the servers that I have a membership to on the left side of the screen
* As a logged in user, I want to be able to view all of the existing memberships for a server that I am a member of on the
right side of the screen.

### Creating a membership

* As a logged in user, I want to be able to enter a code sent to me by an existing user to join a server, from an a form that
appears in the same modal as creating a server
* As a member of a server I want to be able to send an invite code to another user. The code should come from a menu that pops down
from the server name at the top of the channel section

### Deleting a membership

* As an owner/moderator of a server, I want to be able to delete an existing membership for any user (except myself) from a button that
appears when hovering over one of the memberships listed on the right side of the screen.


## Channels

### Viewing Channels

* As a logged in user with a membership to a server, I want to be able to view all of a channels comments/posts

### Creating Channels

* As a moderator/owner of a channel, I want to be able to create a channel by clicking a "+" button in the channel section
  * When I am using the create-channel modal:
    * I can name the channel anything between 1-100 characters. Limited at form level

### Updating Channels

* As a moderator/owner of a channel, I want to be able to update a channel by clicking a cog wheel button in the channel section
  * When I am using the edit channel modal:
    * I can change the name of the channel to anything I want between 1-100 characters
    * The form will allow me to enter as many characters as I want, but the name will be cut off at 100 characters

### Deleting Channels

* As a moderator/owner of a channel, I want to be able to delete a channel by clicking a cog wheel button in the channel section
  * When I am using the edit channel modal:
    * I can delete the channel

## Live Comments and Direct Messages

### Viewing Comments and Direct Messages
* As a logged in user, I want to be able to see new channel comments and direct messages appear in real time 


## Channel Comments

### Creating Comments

* As a logged in user, who is a member of a server, I want to be able to create comments in a channel from a text box at the
bottom of the Channel display area. If the comment is from today, date should say "Today", if it's from yesterday, it should say "Yesterday". Anything else should just be the day month year. All comments include time.

### Updating Comments

* As a logged in user, I want to be able to edit my own comments from a pencil-icon button that appears when I hover the mouse over the comment.

### Deleting Comments

* As a logged in user, who is a member of a server, I want to be able to delete my own comments from a trash can button that appears when I 
hover the mouse over a comment
* As an owner/moderator of a server, I want to be able to delete any comments that exist in my server.


## Direct Threads

### Creating Direct Threads

* As a logged in user, I want to be able to create a direct message thread with any user that is in one of the servers that I have a membership to.
The option to start a direct message thread should appear whenever the mouse hovers over a server member listed on the right side of the screen
* Upon creation of a thread, I should be redirected to that thread, and the name of the thread should be the username of the opposite user.


### Viewing Direct Threads

* As a logged in user, I want to be able to view all of the direct threads that I am in from a list the shows up on the left side of the screen
after clicking a button on the top left area above the list of my associated servers
* When viewing the list of threads, I want to be able to click on any of them and be redirected to that thread.
* At the top of the screen, it should say the name of the other user associated with the thread
* In the center of the screen it should show all of our messages


## Direct Messages

### Creating Direct Messages

* As a logged in user who is part of a Direct Thread, I want to be able to send a message in that thread that can only be viewed by the other
user and me.
* The text box should be at the bottom of the thread, similar to comments.

### Updating Direct Messages

* As a logged in user who is part of a Direct Thread, I want to be able to delete my own messages from a pencil-icon button that appears when I 
hover the mouse over a message

### Deleting Direct Messages

* As a logged in user who is part of a Direct Thread, I want to be able to delete my own messages from a trash can button that appears when I 
hover the mouse over a message