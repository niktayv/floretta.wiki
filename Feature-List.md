Feature List
============

**Project:** [Floretta][floretta-trello]

**Abstract:** this is an unordered feature list, which can be thought as a draft state of the [Backlog][floretta-trello] in Trello. 
It can also be thought as the project's _Roadmap_, or at least as a draft of the Roadmap.
Features from this list will become [issues][issues] in this repository, where they will be discussed by the team.
Issues then should become cards in the Trello board, or dismissed upon the discussion.
Cards are used to track the progress, and can be also used for the communication along the way.

Technical features
-------------------

* A Ruby on Rails application [Done]
* [Shoppe][shoppe-github] e-commerce solution [Done]
* Github repository [Done]
* Cloud9 development environment [Done]
* ~~Ansible playbook~~
* ~~Vagrantfile~~ Dockerfile [Done]
* Staging on Heroku
* Automatic deployment to production
* Continuous integration
* Search within the site
* Payments: PayPal, Stripe, ...
* Delivery of products
* Trello and Github integration using Zapier 

Structural features
-------------------
* Landing page
* Shop: a paginated product index
* Detailed product view
* Buyers's cart page
* Checkout process pages
* About Us page
* Contact Us page
* Delivery (calculator) page
* Delivery tracking page (integration with couriers)
* Search results page
* 404 custom page

Design features
---------------

* Logo
* Color scheme
* Fonts
* Styleguide
* Wireframes
* Mockups
* Page designs
* UI/UX enhancements
    - Interactive turnable product view widget
* [Styleguide][floretta-frontify] = the single place where all the above design requirements are collected and specified

Functional features
--------------------

### User management

* User authentication: users can sign up, log in and log out
* User types: visitor (a non-logged-in user), member (a logged-in user)
* Registered user roles: customer, administrator
* User authorization: users have access to the site areas according to their roles

### Product management

* The site administrator can add products (make them available for selling) [Done]
* The site administrator can edit products (update their attributes) [Done]
* The site administrator can publish products (make them available for customers) [Done]
* The site administrator can un-publish products (make them available for customers) [Done]
* The site administrator can add product variants (make them available for selling) [Done]
* The site administrator can edit product variants (make them available for selling) [Done]
* When a product has variants, the buyer can choose them from the main product's page

### Purchase process

* Visitors can view the shop and detailed product view
* Visitors can add products to a buyer's cart
* Members can proceed to checkout phase
* Visitors are redirected to the log in/sign up page when attempt to checkout
* Members can see and choose payment options
* Members can proceed to payment page
* Members can pay online with the option chosen
* Members can opt for pickup from the store

### Blog management

* The site administrator can create, update, and delete blog posts
* Visitors can read blog posts

### Visitors' site access

* Visitors can see the following (categories of) pages:
  - Landing
  - Shop = Product Index
  - Detailed Product View
  - About Us
  - Contact Us
  - Blog 
  - Delivery Calculator

### Members' site access

* Members can access the following (categories of) pages:
  - all the pages, accessible to visitors
  - user profile page (e.g. where they change their password etc)

### Administrators' site access

* Administrators can access the following (categories of) pages:
  - all the pages, accessible to members
  - new blog post page
  - new product page
* Administrators also have an extended set of controls in the product index view (edit, delete, publish/unpublish)


***

**Nota Bene:** 
- This document is constantly in change! 
- Choose from it to make a viable progress, and update as necessary.
- Unleash your imagination: items from this list become [Trello][floretta-trello] cards only upon a discussion!

[floretta-frontify]: https://app.frontify.com/document/82840 "Floretta - Frontify Styleguide"
[floretta-trello]: https://trello.com/b/dWqCDuV7/floretta "Floretta - Trello Board"
[issues]: https://github.com/yurivyatkin/floretta/issues "Issues"
[shoppe-github]: https://github.com/tryshoppe/shoppe "Shoppe - Github Repository"