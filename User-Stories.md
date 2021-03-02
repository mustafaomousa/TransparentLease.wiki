# User Stories
# Sign Up
* As a unregistered and unauthorized user, I want to sign up for TransparentLease via the sign-up page.
> * ## When I'm on the **/signup** page and indicate I am a normal user:
> * I would like to be able to enter my username, email, password, header, and bio, as well as upload a profile image.
> * ## When I'm on the **/signup** page and indicate I am a Dealer/Broker:
> * I would like to be able to enter my broker name, username, email, password, address, header, bio, as well as upload a profile image and specify whether I work for a dealer or not.
> * ## When I input invalid data into the sign-up form:
>  * I would like the form to inform me of the errors that have been encountered that way I may correct my inputs.


# Log In
* As a unregistered and unauthorized user, I want to login to TransparentLease via the login page.
> * ## When I'm on the **/login** page and indicate I am a normal user:
> * I would like to be able to enter my username and password in order to login.
> * ## When I'm on the **/login** page and indicate I am a Dealer/Broker:
> * I would like to be able to enter my username and password in order to login.
> * ## When I input invalid data into the login form:
> * I would like the form to inform me of the errors that have been encountered that way I may correct my inputs.


# Broker Deals
* As a registered and authorized Dealer/Broker, I want to create/edit/delete "Broker Deals" that are displayed on my "Broker Page"
> * ## When I'm on the **/deal/create** page and I am a logged in Dealer/Broker:
> * I would like to be able to enter deal information to create a "Broker Deal".
> * ## When I'm on the **/deal/manage** page and I am a logged in Dealer/Broker:
> * I would like to be able to edit/delete/snooze/advertise deal information.
* As a registered and authorized User, I want to inquire and pin specific "Broker Deals" that are displayed on a "Broker's Page"
> * ## When I'm on the **/:broker_username** page and I am a logged in User:
> * I would like to be able to submit an "inquiry" on specific "Broker Deals" by selecting "Inquire" next to the deal in the Deal Chart.



# Comments
* As a registered and authorized User, I want to create/edit/delete "User Comments" that are displayed on a "Broker's Page"
> * ## When I'm on the **/:broker_username** page and I am a logged in User:
> * I would like to be able to submit/edit/delete a comment in the "Broker Comments" section at the bottom of the "Broker Page".
* As a registered and authorized Dealer/Broker, I want to be able to reply and pin "User comments" on my "Broker Page"
> * ## When I'm on the **/:broker_username** page that I am the owner of and I'm a logged in Dealer/Broker:
> * I would like to be able to pin/reply "User Comments".




# Deal Alerts
* As a registered and authorized User, I want to create/edit/delete "Deal Alerts".
> * ## When I'm on the **/:username** page and I am a logged in User:
> * I would like to be able to create/edit/delete a "Deal Alert" in the "Deal Alert" section of my profile.
> * ## When I'm on the **/** page and I am a logged in User:
> * I would like to be able to see and dismiss any "Deal Alerts" I may have set that have become available.



# Lease Calculator
* As a registered and authorized User and unregistered and unregistered User, I want to calculate and save a deal.
> * ## When I'm on the **/calculator** page:
> * I would like to be able to calculate a "Deal" after being calculated using the required inputs.
> * I would like to be able to save a "Deal" in pdf format after being calculated using the required inputs.
