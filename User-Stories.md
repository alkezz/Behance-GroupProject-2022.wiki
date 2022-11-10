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

## Portfolios
* As a logged in user, I want to be able to create a portfolio
  * When a portfolio is created, I should be able to upload pictures to the portfolio
  * When a portfolio is created, we should be redirected to that portfolio
* As a logged in user, I want the ability to edit my portfolio as well as delete when I want
* As a logged out user, I should have the ability to see other portfolios on the main page and click into them
  * When a portfolio is clicked, we will be redirected to "/gallery/:portfolioId
* As a user when I navigate to someone's profile, I should be able to see their projects as well as their total likes

## Comments
* As both a logged in and logged out user, I should have the ability to see comments on portfolios.
* As a logged in user, I should be able to leave comments on other peoples portfolios, as well as my own.
* As a logged in user, we should be able to delete our comments created as well as edit them.

## Likes
* As a logged in user, I should have the ability to leave a like on portfolios and leave a like on my own portfolio.
* As a logged in user, I should be able to unlike a portfolio when needed.
* As a logged out user, I should be able to see other likes on portfolios but not leave a like.

## Follows
* Logged in users will have the ability to follow other users
* Logged in users will have a profile page with a follow button as well as a follow button on portfolios
* Both logged in and logged out users can see user profiles
  * But only logged in users have the ability to follow
* Logged in users can unfollow other users
