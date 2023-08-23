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
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Restaurants

### Create Restaurants

* As a logged in user, I want to be able to create new restaurants.
  * When I'm on the `/new-restaurant` page:
    * I can fill out a form with the information to create a new restaurant such as its name, restaurant logo/image, location, and menu items

### Viewing Restaurants

* As a logged in _or_ logged out user, I want to be able to view a selection of all restaurants for delivery
  * When I'm on the `/restaurants` page:
    * I can view the 5 closest restaurants to my location.
      * So that I can read and choose the restaurant that I want to order from.
      * I can also see their general ratings from 1-5 stars

* As a logged in _or_ logged out user, I want to be able to view a specific restaurant and its associated menu and reviews.
  * When I'm on the `/restaurants/:id` page:
    * I can view the content of the restaurant, as well as the associated menu items and reviews.
      * So that I can read and interact with the menu items and reviews in order to choose to order from this restaurant or not

### Updating Restaurants

* As a logged in user, I want to be able to edit my restaurants by clicking an Edit button associated with the restaurant 
  * When I'm on the `/restaurants/:id`, or `/users/:id/restaurants` pages:
    * I can click "Edit" to make permanent changes to the restaurants I have posted.
      * So that I can fix any errors I make in my restaurants listing.

### Deleting Restaurants

* As a logged in user, I want to be able to delete my restaurants by clicking a Delete button associated with the restaurant 
  * When I'm on the `/restaurants/:id`, or `/users/:id/restaurants` pages:
    * I can click "Delete" to permanently delete a restaurant I have posted.
      * So that when I realize I shouldn't have publicly announced/released my restaurant I can remove it

## Reviews

### Create Reviews

* As a logged in user, I want to be able to post new Reviews.
  * When I'm on the `/restaurants/:id` page I should be able to click a new Review button that pops up a modal that includes a form to put my review:
    * I can fill out a form with the information to create a new review such as the number of stars and a description of the review

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view a selection of all the reviews a restaurant has 
  * When I'm on the `/restaurants` page:
    * I should be able to view the number of reviews a restaurant has and their average rating
  * When I'm on the `/restaurants/:id` page:
    * I should be able to see all the reviews for a given restaurant, including their description and rating, and who it was made by

### Updating Reviews

* As a logged in user, I want to be able to edit my Reviews by clicking an Edit button associated with the Restaurant
  * When I'm on the `/restaurants/:id` my review should have an edit button that pops up a modal that includes a form that is prepopulated with the current information to be edited:
    * I can click "Edit" to make permanent changes to Reviews I have posted.
      * So that I can fix any errors I make in my Review.

### Deleting Reviews

* As a logged in user, I want to be able to delete my Reviews by clicking a Delete button associated with the Restaurant 
  * When I'm on the `/restaurants/:id` my review should have an delete button that pops up a modal that includes a confirmation to make sure the user really wants to delete their review:
    * I can click "Delete" to permanently delete a Review I have posted.
      * So that when I realize I experienced a change in my order/delivery I am able to change my review to reflect that change.


## Shopping Cart

### Add Items to the shopping cart

* As a logged-in user, I want to be able to add any menu items I want to my cart.
  * When I'm on the `/restaurants/:id` page I should be able to click an add to cart button:
    * Once clicked it should be added to the current users cart

### View all products in the cart

* As a logged-in user, I want to be able to view my entire cart
  * When I'm on the `/cart` page:
    * I should be able to view the items that I have added to my cart including their individual price, fees,taxes, etc, and the total price
    * The user should see a confirmation button to proceed with their order (COMING SOON DOESNT WORK)

### View all products in the cart
  


## Menu Items

### Add menu items to their restaurants

* As a logged-in user, I want to be able to add new menu items to my restaurants.
  * When I'm on the `/restaurants/:id` page I should be able to click a add menu item button that pops up a modal that includes a form to put my new item:
    * I can fill out a form with the information to create a new item such as the price, image, etc

### View all menu items on the restaurant's page

* As a logged in _or_ logged out user, I want to be able to view a selection of all the items a restaurant has 
  * When I'm on the `/restaurants/:id` page:
    * I should be able to see all the items for a given restaurant, including their description, rating, price, etc

### Update menu items

