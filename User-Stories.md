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

* As a logged in user, I want to be able to create new Server.
  * When I'm on the `/new-server` page:
    * I can write the server name. 
    * I can upload an icon/image for the server (bonus)
    * I am the moderator of the server I create by default
    * A "General" channel is created by default
    * Process/form done via modal


### Viewing Servers

* As a logged in user, I want to be able to view a Server that I have a membership with.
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

## Channels

### Viewing Channels
* As a logged in user with a membership to a server, I want to be able to view all of a channels comments/posts

### Creating Channels
* As a moderator/owner of a channel, I want to be able to create a channel by clicking a "+" button in the channel section
  * When I am using the create-channel modal:
    * I can name the channel anything between 1-100 characters
    * The form will allow me to enter as many characters as I want, but the name will be cut off at 100 characters

### Updating Channels
* As a moderator/owner of a channel, I want to be able to update a channel by clicking a cog wheel button in the channel section
  * When I am using the edit channel modal:
    * I can change the name of the channel to anything I want between 1-100 characters
    * The form will allow me to enter as many characters as I want, but the name will be cut off at 100 characters