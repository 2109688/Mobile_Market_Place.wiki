![](aa4b94bc64c10157b8945891b387174d66c81bf3)# INTRODUCTION :
The Market-place is an online store, designed to help people access products easier. This document will provide an overview of market-place, the functionalities of it, decisions made to make it better and constraints faced when making the application

# GOALS AND CONSTRAINTS
- The web-based app needs to be able to create and save profiles, thus be able to capture and save login details. The passwords saved needs to be encrypted for security in the system.
- It needs to have a cart so that users can be able to add all the products they want to purchase and checkout at once.
- It must have an online encrypted payment option, which might not be an easy task to achieve, so it will stick to payment on delivery at the moment.
- Having all variety of product is also not easy achievable, so we will start will a small amount of product which will be added as time goes on.
- products should be saved to cut even if user logs out.
- It must be able to capture location details.
- User should be able to view history of previously purchased products

# THE MARKET PLACE FUNCTIONALITIES
- Registration and Login
- view product and add to cart
- clear cart
- add delivery location
- check-out product
- view history


## Registration and Login
Upon registration, a user must create profile, with an email address that does not exist in the system(unique-primary key). The password entered by user upon registration must exceed a minimum number of characters which is then encrypted. The information is then saved into firebase. When user logs in, the information entered is compared to the information that was saved in firebase.

## View product and add to cart
The user is able to view the product at hand, see the price and see product description if available. The user must then add the product to cart if they wish to purchase it. 

## Clear cart
removes all the products that were previously selected by the user upon click

## Add delivery location
User location entered is saved for delivery of the product purchased. The user will select one of the pick-up points already saved or will enter their own delivery location which will be saved in the database for future use


## check-out product
Upon selection, order is added to database, on list of products in line for delivery. An email is them sent to user to alert them when products leaves warehouse for delivery.

## view history
after the user has made a purchase, the purchases made by the user should be added to history, so the user can be able to view all products previously purchased


# Architecture overview
- User Interface layer
- Process layer
- Storage layer

The User interface is where the user interacts with the web-based app. The classes in the user interface are used to communicate with the system. The classes that exist support entering and saving user information, viewing products that are available for purchase, adding and checking out selected products.

The process layer has all the classes that executes all the information retrieved to the system with the database, that is, placing the orders, sending and retrieving user details, encrypting password.

The Storage layer has the classes that saves the user information, the list of products that are available and the list of orders made.


# Use Case Diagram
![](https://github.com/2109688/Mobile_Market_Place/blob/83b2c1cc93a1985acaf4f2eac1ed27de4e54d54e/Use%20case%20diagram.png)

# Process View (Sequence Diagram)
![](https://github.com/2109688/Mobile_Market_Place/blob/83b2c1cc93a1985acaf4f2eac1ed27de4e54d54e/Process%20view%20(sequence%20diagram).png)

# Process View (Activity Diagram)
![](https://github.com/2109688/Mobile_Market_Place/blob/dba2733fcc1fcceedcd467f243b8287b6e73665b/create%20and%20login.png)

![](https://github.com/2109688/Mobile_Market_Place/blob/dba2733fcc1fcceedcd467f243b8287b6e73665b/addToCart.png)

![](https://github.com/2109688/Mobile_Market_Place/blob/dba2733fcc1fcceedcd467f243b8287b6e73665b/checkout.png)

![](https://github.com/2109688/Mobile_Market_Place/blob/dba2733fcc1fcceedcd467f243b8287b6e73665b/wallet.png)

![](https://github.com/2109688/Mobile_Market_Place/blob/dba2733fcc1fcceedcd467f243b8287b6e73665b/order%20hsitory.png)

![](https://github.com/2109688/Mobile_Market_Place/blob/dba2733fcc1fcceedcd467f243b8287b6e73665b/Logout.png)

# Development View (Component Diagram)
![](https://github.com/2109688/Mobile_Market_Place/blob/83b2c1cc93a1985acaf4f2eac1ed27de4e54d54e/development.png)

# Logical View (Class Diagram)
![](https://github.com/2109688/Mobile_Market_Place/blob/83b2c1cc93a1985acaf4f2eac1ed27de4e54d54e/Logical%20view%20(class%20diagram).png)

# Logical View (State Diagram)
![](https://github.com/2109688/Mobile_Market_Place/blob/83b2c1cc93a1985acaf4f2eac1ed27de4e54d54e/Logical%20View%20(State%20Diagram).png)

# Physical View (Deployment Diagram)
![](https://github.com/2109688/Mobile_Market_Place/blob/83b2c1cc93a1985acaf4f2eac1ed27de4e54d54e/physical.png)
