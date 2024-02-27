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
* As a logged in or non logged in user, you should be able to view all the businesses that are a part of Gulp.
     * When I'm on the `/`(HomePage) page:
          * You will see a button on the top right that navigates you to `/businesses`
               * This will show you a list of all the businesses that are a part of Gulp.

### Create
* As a logged in user, you should be able to create a new business.
     * When I'm on the `/`(HomePage) page:
          * You will see a button that says 'Create A New Business'
               * When you click on this button, it will navigate you to `/businesses/new`
                    * This page will show you a form for you to create a new business.

### Edit
* As a logged in user, you should be able to edit the businesses that you own.
     * You will see an account button that contains a dropdown menu
          * When you see the dropdown menu, you will see a label/button that navigates `/businesses/manage`:
               * When you are on that page, you will be able to view all the businesses you own as well as an edit button with each business.
               * When you click on the edit button, it will bring up a modal that allows you to edit your business.

### Delete
* As a logged in user, you should be able to delete the businesses that you own.
     * You will see an account button that contains a dropdown menu
          * When you see the dropdown menu, you will see a label/button that navigates `/businesses/manage`:
               * When you are on that page, you will be able to view all the businesses you own as well as a delete button with each business.
               * When you click on the delete button, it will bring up a modal asking if you want to delete your business.

## Reviews
### View
* As a logged in or non logged in user, you should be able to view all the reviews of each business.
     * When I'm on the `/`(HomePage) page:
          * You will see a button on the top right that navigates you to `/businesses`
               * This will show you a list of all the businesses that are a part of Gulp.
               * Clicking on the business will bring up the business details.
               * If you scroll to the bottom of the page, you will see all the views and rating of the said business.

### Create
* As a logged in, you should be able to write a review for each business.
     * When I'm on the `/`(HomePage) page:
          * You will see a button on the top right that navigates you to `/businesses`
               * This will show you a list of all the businesses that are a part of Gulp.
               * Clicking on the business will bring up the business details.
               * If you are not the owner of the business, you will be able to leave a review by clicking on the button up top.

### Edit
* As a logged in user, you should be able to edit the reviews that you wrote.
     * You will see an account button that contains a dropdown menu
          * When you see the dropdown menu, you will see a label/button that navigates `/reviews/manage`:
               * When you are on that page, you will be able to view all the reviews that you wrote as well as an edit button.
               * When you click on the edit button, it will bring up a modal that allows you to edit your review.

### Delete
* As a logged in user, you should be able to delete the reviews that you wrote.
     * You will see an account button that contains a dropdown menu
          * When you see the dropdown menu, you will see a label/button that navigates `/reviews/manage`:
               * When you are on that page, you will be able to view all the reviews that you wrote as well as a delete button.
               * When you click on the delete button, it will bring up a modal asking if you want to delete your view.