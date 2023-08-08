# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want almost complete access to the customer facing website and be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email and preferred password on a clearly laid out form.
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
    * I can log out of my account and be redirected to the homepage.
      * So that I can easily log out to keep my information secure.

## Checkout Cart

### Checkout Cart

* As a logged in user, I want to be able to "purchase" products on the website.
  * When I'm looking at products I can add them to my cart.
  * When I'm on the `checkout` modal:
    * I can edit, remove and submit the contents of my cart for purchase.

### Viewing Checkout Cart:

* As a logged in _or_ logged out user, I want to be able to view a complete selection of products to purchase.
  * In order to add any of the products into the checkout cart I must login:
    * Once logged in, I can add products to the checkout cart contents and choose if I want to purchase them.
     
### Edit/Delete Checkout Cart Items:
* As a logged in user, I will to be able to view the checkout cart and modify it's contents.
  * When I'm on the checkout cart modal:
    * I can view the content of the Cart, while remaining on the page I was viewing.
      * Here, I can add or subtract the quantity of any of the products I have in my cart as well as delete them from the cart.

## Reviews

### Create Review

* As a logged in user, I want to be able to post new reviews of products I have purchased.
  * When I'm on the product page:
    * I can write and submit a new Review of that product.
      * So that I can share my thoughts and memes with my friends.

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view any of the reviews people have made on a product with an average star rating above the reviews.
  * When I'm on a product item page:
    * I can view the ten most recently posted Reviews.
      * So that I can read and make a more informed decision of my purchase.

### Updating Reviews

* As a logged in user, I want to be able to edit reviews I have previously written by clicking an Edit button associated with the review where that product is listed for sale.
  * When I'm on the `/products/:productId` page:
    * I can click "Edit" to make permanent changes to Reviews I have posted.
    

### Deleting Reviews

* As a logged in user, I want to be able to delete my reviews by clicking a Delete button associated with the review.
  * When I'm on the`/products/:productId` page:
    * I can click "Delete" to permanently delete a review I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.