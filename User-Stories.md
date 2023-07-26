# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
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
    * I can log out of my account and be redirected to a page displaying recent product listings.
      * So that I can easily log out to keep my information secure.

## TeeBay Listings

### Home page
* As a logged in _or_ out user, I want to be able to view a selection of the most recent product listings
  * When I'm on the `/` page:
    * I can view the thirty most recently posted products
      * So that I can view any tee shirt.

### Create a Tee Listing

* As a logged in user, I want to be able to post new product listings.
  * When I'm on the `/sell` page:
    * I can upload and submit a new product listing.
      * So that I can share my thoughts and memes with my friends.

### Viewing Tee Listings

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent product listings.
  * When I'm on the `/listings` page:
    * I can view the thirty most recently posted product listings.
      * So that I can view, sell, or purchase any tee shirt.

* As a logged in _or_ logged out user, I want to be able to view a specific product listing and its associated reviews.
  * When I'm on the `/listings/:id` page:
    * I can view the details of the tee shirt, as well as the associated reviews.
      * So that I can gather information, sell, or purchase the tee shirt.

### Updating Tee Listings

* As a logged in user, I want to be able to edit my product listing by clicking an Edit button associated with the tee shirt.
  * When I'm on the `/listings`, `/listings/:id`, or `/users/:id/listings` pages:
    * I can click "Edit" to make permanent changes to product listings I have posted.
      * So that I can fix any errors I make in my listing.

### Deleting Tee Listings

* As a logged in user, I want to be able to delete my product listing by clicking a Delete button associated with the tee shirt.
  * When I'm on the `/listings`, `/listings/:id`, or `/users/:id/listings` pages:
    * I can click "Delete" to permanently delete a product listing I have posted.
      * So that when I realize I no longer want to sell a tee shirt, I can remove the listing completely. 

## TeeBay Cart

### Viewing Tee Cart Items

* As a logged in, I want to be able to view tee shirts in the cart.
  * When I'm on the `/cart` page:
    * I can view all tee shirts in cart.
      * So that I can review my tee shirts before purchase.

### Updating Tee Cart Items

* As a logged in user, I want to be able to edit the cart by clicking an Edit button associated with my order.
  * When I'm on the `/cart` page:
    * I can click "Edit" to make permanent changes to my cart.
      * So that I can fix any errors I make in my cart.

### Deleting Tee Cart Items

* As a logged in user, I want to be able to delete a tee shirt from my order by clicking a Delete button associated with the tee shirt.
  * When I'm on the `/cart` page:
    * I can click "Delete" and receive confirmation to permanently delete a tee shirt from my order.
      * So that when I realize I no longer want to purchase a tee shirt, I can remove the tee shirt completely. 

## TeeBay Reviews

### Create a Tee Review

* As a logged in user, I want to be able to post new tee shirt reviews on shirts I've purchased.
  * When I'm on the `/listings/:id` page:
    * I can create and submit a new product review.
      * So that I can share my thoughts on the product with others.

### Viewing Tee Reviews

* As a logged in _or_ logged out user, I want to be able to view the most recent tee shirt reviews of a specific product.
  * When I'm on the `/listings/:id` page:
    * I can view the most recently posted product reviews.
      * So that I can view other buyer's thoughts on the product.

### Updating Tee Reviews

* As a logged in user, I want to be able to edit my tee shirt review by clicking an Edit button associated with the tee shirt review.
  * When I'm on the `/listings/:id` page:
    * I can click "Edit" to make permanent changes to tee shirt review I have posted.
      * So that I can fix any errors I make in my review.

### Deleting Tee Reviews

* As a logged in user, I want to be able to delete my tee shirt review by clicking a Delete button associated with the tee shirt review.
  * When I'm on the `/listings/:id` page:
    * I can click "Delete" and receive confirmation to permanently delete a tee shirt review I have posted.
      * So that when I realize I no longer want to review a tee shirt, I can remove the review completely. 