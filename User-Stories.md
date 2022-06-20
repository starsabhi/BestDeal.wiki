# Sign-up and Log-in 
* As visitor for BestDeal site, I will be able to Sign-up if I don't have account

`Acceptance Criteria`
- [ ] In the Nav bar there will be button for Sign-up
- [ ] After clicking on Sign-up button visitor will redirect to sign-up page
- [ ] After submitting valid form account will be created in BestDeals and it will redirect new user to home page.

* As user I will be able to log-in to use all features of BestDeal

`Acceptance Criteria`
- [ ] In the Nav bar there will be button for Log-in
- [ ] After clicking on Log-in button visitor will redirect to log-in page
- [ ] After submitting valid form user will redirect to home page.

# Splash Page
* Anyone who write correct url or click on BESTDEAL Site will be first directed to splash page
`Acceptance Criteria`
- [ ] please enter correct url `https://bestdeal-zone.herokuapp.com/` 

* As a  user I can view BESTDEAL splash page
`Acceptance Criteria`
- [ ] As a login user when you logged out. You will be redirected to splash page.


# Home page
* As logged-in user user of BestDeal site, I will be able visit Home page after clicking BESTDEAL icon in nav bar

`Acceptance Criteria`
- [ ] If you are in any other page in BestDeal app only one click on logo in Nav bar will take you up to Home page.

* If you are logged out user and want to visit products page there will be button with changes size on splash page which will redirect you to products page.
`Acceptance Criteria`
- [ ] On splash page there will button with changing size on splash page which will redirect you to products page. Where you can view all products

## Product detail page
* As logged-in user  I will be able click on product which are listed in home page which will take me to product detail page.
`Acceptance Criteria`
- [ ] All product shown are home page must be clickable with images

## Reviews (FULL CRUD)

**CREATE**

* As logged-in user I will be able to write review about product on product detail page

`Acceptance Criteria`
- [ ] As only logged-in user can view Write a review button in product detail page
- [ ] After clicking on it modal will pop up and you can submit review with valid form fields

**READ**

* As logged-in or logged out user I can view reviews on product detail page.

 `Acceptance Criteria`
- [ ] Below product information there will be reviews section, where anyone can see all reviews for that product 

**UPDATE**

* As logged-in user only I will be able to update only my own reviews

`Acceptance Criteria`
- [ ] As logged-in user only I can view edit a review button in my review box on product detail page
- [ ] After clicking on it modal will pop up and you can edit and submit review with valid form fields

**DELETE**

* As logged-in user only I will be able to delete my own review

`Acceptance Criteria`
- [ ] As logged-in user only I can view delete button in my review box on product detail page
- [ ] After clicking on it modal will pop up for confirmation
- [ ] After clicking 'Yes' confirmation modal my review will be deleted permanently  


## Order (FULL CRUD)

**CREATE**

* As logged-in I will be able select my product and add them to my order

`Acceptance Criteria`
- [ ] As logged-in user I can view 'Confirm Order' button in order review page
- [ ] After clicking on it, modal will pop up for final conformation and order will be added to your orders page
- [ ] After clicking on 'Add To Order' button that product will be added in my Order 

**Read**

* As logged-in user only I will be able to view my order details or my previous orders (How many product did I choose,..)

`Acceptance Criteria`
- [ ] As logged-in user only I will be able to MyOrder button will be visible in Nav Bar with total number of items
- [ ] After clicking on MyOrder icon I will be redirect to Order detail page where I can view all product that was added by me 

**Update**

* As logged-in user only I will be able edit my Order (only if it order is not completed) where I can edit total number of items of same product in my order List

`Acceptance Criteria`
- [ ] As logged-in user in my order detail page only I will be able to see total number of items 
- [ ] only if order is not completed update button will visible to me
- [ ] after clicking on update button it will redirect to me for update order page 
- [ ] In  update order page there will be update button after clicking modal will pop up and you can update quantity of that item
- [ ] After submission update order you can see changes made in your order in order detail page 


**DELETE**

* As logged-in user only I will be able delete product from my order

`Acceptance Criteria`
- [ ] As logged-in user in my order detail page there will be delete button in front of each order box
- [ ] After clicking 'delete' button' that product will be deleted from Order  


## Shopping Cart (FULL CRUD)

**CREATE**

* As logged-in I will be able select my product and add them to my cart

`Acceptance Criteria`
- [ ] As logged-in user I can view 'Add To Cart' button in product detail page
- [ ] After clicking on 'Add To Cart' button that product will be added in my Order 


**Read**

* As logged-in user only I will be able to view my cart (How many product did I choose,..)

`Acceptance Criteria`
- [ ] As logged-in user only I will be able to Cart icon will be visible in Nav Bar with total number of items
- [ ] After clicking on Cart icon I will be redirect to Cart detail page where I can view all product that was added by me 

**Update**

* As logged-in user only I will be able edit my Cart where I can edit total number of items of same product in my CartList

`Acceptance Criteria`
- [ ] As logged-in user in my cart detail page only I will be able to see total number of items 
- [ ] After clicking update button which is inside each item box modal will pop up for update quantity  
- [ ] After selecting item quantity that 

**DELETE**

* As logged-in user only I will be able delete product from my Shipping Cart

`Acceptance Criteria`
- [ ] As logged-in user in my shopping Cart detail page there will be delete button in front of each product in cart
- [ ] After clicking 'delete' button that product (with all quantities) will be deleted from Cart