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
          * I would like the website to log me in upon successful completion of the lob-up form.
               * So that I can seamlessly access the site's functionality
     * When I enter invalid data on the log-up form:
          * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
               * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
     * When I'm on either the /signup or /login pages:
          * I can click on a Demo User button to log me in and allow me access as a normal user.
               * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
     * While on any page of the site:
          * I can log out of my account and be redirected to a page displaying Businesses.
               * So that I can easily log out to keep my information secure.

## Businesses
### View
* As a logged in or non logged in user, you should be able to view and search all the businesses that are a part of Gulp.

### Create
* As a logged in user, on the splash page:
      * You should see a drop down menu that allows you to see all the businesses that you own.

### Edit
* As a logged in user, you are able to access to the drop down menu that routes you to the manage business page.
     * On the Manage Business Page, you are able view and edit all the business you own.

### Delete
*  As a logged in user on the manage business page, you are able to see a delete button which brings up a modal to delete a business that you own.

## Reviews
### View
* On each business individual details, you are able to see all reviews posted by other users on your business at the bottom of the page.

### Create
* As a logged in user, if you are not the owner of the business, you are able to create a review for the business.

### Edit
* As a logged in user, if you are the owner of the review, there should be a edit/update button which brings you to a modal that allows you to change your review.

### Delete
* As a logged in user, there should be a delete button for the review if you are the owner of the review.