## Sign-Up
A new user should be able to create an account via a sign-up form
- [ ] A link in the nav bar will direct to Sign Up form (only when not already logged in)
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] The new user will be redirected to homepage displaying welcome message with their name in the nav bar indicating that the account has been created and user is logged in. 



## Log-in
As a registered user I want to be able to login via the log-in page
* When on the `/login` page, I would like to be able to enter my email or username and password
  * I would like to be logged into my person account upon successful completion of the login form
    because I want to access the website question/answer database and my personal account
* When I enter invalid data on the log-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.

## Demo User
As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me *to visit the site as a guest without signing up or logging in.
* When I'm on either the `/signup` or `/login` pages:
  * I can click on a Demo User button to log me in and allow me access as a normal user.
  * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log-Out
As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
* While on any page of the site:
  * I can log out of my account and be redirected to `/` page displaying recent questions and answers.
  * So that I can easily log out to keep my information secure.

### Splash page / Home page

- All users should see things below in order to use the website:
   - Festive item cards that link to product pages
   - Nav bar with sign-in/-up/-out functionality
   - Search 
   - Category links (Bonus)

### Product Listing
- All users can view the products
 - selected products on the homepage (10-20 items) 
 - all items belonging a CATEGORY on separate page, as a list or table
- Logged-in users can add a product so they can sell it
 - Button on the navbar that says "SELL ITEM"
   - Clicking on the link takes you to the page that has the SELL ITEM form
   - The form contains all the fields for required information
     - Name
     - Price
     - Image
     - Description
     - Category
- Logged-in users can delete listed items
  - On the product page, there should be a delete button?
- Logged-in users can update listed items
  - On the product page, there should be an edit button that takes you back to the pre-filled add form

### Individual Product Page
- Users should be able to see all the relevant information and buttons:
  - Picture, price, description, etc
  - Button to add to cart with field of QUANTITY
- The page should also show reviews

### Product Reviews
- On the products page, the logged-in should be able to click on a button to add a review
  - A modal/form/etc show up where the user can enter their REVIEW + Rating, and can submit
- For existing reviews, the users will be able to edit & delete their own reviews
  - They click on an edit button, and are taken to a modal/form to edit the review
  - They can also click on the DELETE button to delete their review
- All users can see reviews

### Shopping Cart
- There is a status icon for the shopping car in the NavBar
  - The status icon displays the number of items in the cart
  - Clicking on the icon will take you to the page dedicated to the shopping cart
- The shopping cart page will have:
  - List of items and their price/name/etc
  - Total price of the purchase
  - Fake checkout button that says "Thank you for your purchase" and nulls the cart
- All users can add items to shopping cart from the product page
- Users will be able to adjust number of items in cart  
  - using +/- buttons next to the item name
  - or using explicit input field
  - DELETE the item (regardless of quantity) using a delete button

### Search
- All users should see a search bar below the navbar
- All users can enter product name into the search bar
  - When they press enter, the search is executed on the backend, and the user is presented with a list of items that match the search query.
  - Items are presented just like card on the main page, and you can click on a card to be take to the item's page

### Bonus: Category
- On the splash page, there are links to the category pages.
  - Clicking the category card/link takes you to a list of products of that category
- Category is also one of the fields in the ADD ITEM form
- There are going to be just 6 categories