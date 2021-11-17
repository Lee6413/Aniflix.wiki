# User Stories

## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/users/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form. So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/users/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form. So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/users/signup` or `/users/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying login page.
      * So that I can easily log out to keep my information secure.

## Profiles
* As a logged in user, I would like to be able to edit a user profile so that I can change the name or avatar to my liking.
   * While on the "Who's watching page":
     * I can click the 'Manage Profiles' button below the row of profiles
     * Then, I would like to edit the avatar picture or username and be able to delete the profile alltogether.

## Watchlists
* As a logged in user, I want to be able to add shows to custom watchlist for personal organization.
   * While on the 'Shows' page: 
     * I can click the 'Watchlist' button a model will appear with an add button to create watchlist and a button will appear to delete a watchlist.
     * Inside a single show page, I have the option to add a show to my watchlist
