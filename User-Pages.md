#  User Stories

##  Auth: 
As an unregistered and or an unauthorized user, looking for a platform to send and receive payments for everyday goods and services amongst my peers, I want the option to sign up for a Cashmo account or log into my Cashmo account
	
##  Acceptance Criteria: 
* A user would land on a splash page with information about the site and all that it offers 
* On the header there are two options, to either login or sign up.
* When the user clicks to sign up will pop up with the required fields the user needs to fill out(first and last name, username, email). Once the user clicks submit they will have officially created an account.
* If the user already has an account they can click the log-in button instead on the splash page.
* That will lead them to a login modal that requires a valid email and password combination followed by clicking a submit button to allow access to the account.

# Payment Method:  
As a User of Cashmo I want to upload my payment method details (16-digit credit card-fake numbers as long it is in CC format) This allows me to make payments for requests that I may receive from other users.

##  Acceptance Criteria:
* A user will have a link named Payment Method on the left side of the logged-in page.
* When that link is clicked, if the user does not have a card already added, an “add a payment method” button will be available when clicked it will open a modal that accepts a 16-digit CC number and a month/year expiration (month and year must be in the future and not before the current date)
* After the card is added, the Payment method page will show the newly added card. 
* A user can update said card, by deleting the one in place and adding a new one.

# Transactions: 
As a User of Cashmo I want to be able to see all of my transactions, I want to easily send money to other users, or receive payment from other users, by sending a payment request. This makes managing and keeping documentation of my finances a lot easier.

##  Acceptance Criteria:
* When a user first logs in, the user will see a list of all the transactions on the home page from the logged-in user as well as any other users that are on the user's favorites, The transactions will state who is sending it and to whom it is being sent. With a comment.
* The user logged in will have a button on the left side of the screen that reads, Pay or Request. Upon clicking that button the user will be redirected to another page, with a form for making either a payment or a request. The amount, to whom it is being sent and comment are all required fields on the form.
* If a payment or request is made it will populate the transaction feed on the home page.
* On the left side of the homepage, there will be another link that will read “Incomplete” this will take the user to another page, that will list any incomplete transactions. 
* The incomplete transactions page, will list any requests the user has made, that are still pending. And also will list any requests made to the user, which the user receiving the request can either accept or reject.


# Comments: 
As a user of Cashmo I want to be able to comment on transactions between other users that are on my favorites.

## Acceptance Criteria: 

* Under a transaction on the home feed, the user can click on the message button and that will allow the user to write and submit a comment.
* The user will now be able to see the comment under the transaction
* The user will see a delete button on any comment that the user has posted, allowing them to delete the comment posted.

#  Favorites: 
As a user, I want to be able to add other users as my friends so that I can see the transactions that they make on my feed and leave comments so that I can interact with my friends.

## Acceptance Criteria: 

* User will be able to click on another user profile, on there they will have a button option that reads ‘Add as a friend’ this will add that user to a list of the current user's friends.
* On the left side of the page, there will be an option that will read “Your Friends”, when the user clicks on this it will lead to a page that has a list of all the current user's friends, when clicked on the friend it will lead to that friends profile page.
* A User is able to also unfriend/delete a friend.
