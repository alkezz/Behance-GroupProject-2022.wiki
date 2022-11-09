# User Stories

## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.
### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a the landing page.
      * So that I can easily log out to keep my information secure.

## Song/Playlists
* As a logged in user, I want to be able to listen to music while navigating the site
  * While listening to the song, I want to be able to add it to a playlist
* As a logged in user, I want the ability to create playlists and add music to them
  * When a playlist is created, I want to be redirected to the new playlist at "/playlist/:playlistId"
* As a logged in user, I want the ability to remove playlists I created, as well as remove music from playlists.
* As a logged in user, I should have the ability to edit my playlist name/image/description
* As a logged out user, I want to be able to see playlists

## Search
* As both a logged in and logged out user, I should have the ability to use the search functionality to look up music and playlists.
* Search results should be filtered by category for both logged in and logged out users.

## Continuous Play While Navigating Site
* As a logged in user, I should have the ability to play music within the music player.
* Music should be continuous as user navigates the site until a new song is played.
* Logged out users should not have the ability to play music.
* Logged in users should have the ability to queue up music that will play when prior song ends.

## Following Playlists/Friending Users
* Logged in users will have the ability to follow other users
* Logged in users will have a profile page with a follow button
* Both logged in and logged out users can see user profiles
  * But only logged in users have the ability to follow
* Logged in users can follow playlists created by other users as well as playlists created by Clarify
* Logged in users can unfollow playlists as well as unfriend other users
