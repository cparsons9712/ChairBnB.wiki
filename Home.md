# Welcome to the ChairBnB wiki!
Live version Link: https://chair-bnb.onrender.com/

Chair Bnb is an AirBnB clone with a haunted house theme. It allows users to view/book/list haunted houses to rent for a night.

## Live version Link: 
https://chair-bnb.onrender.com/

## Technologies Used
* Javascript
* React
* Redux
* Express
* PostgreSQL
* CSS
* HTML
* AWS
* Render

## Database Schema
![dbSchema](https://github.com/cparsons9712/ChairBnB/assets/114779120/fac9df7e-95ae-4ab1-aa24-53d2df05e8ce)

## Feature List// User Stories
### Landing Page
* As a site visitor or authenticated user, I want to see a list of spots offered for rent with a thumbnail image, location, and price.
### Spot Details
* As a site visitor or authenticated user, I want to see a minimum of 1 image (preview image) on the spot's details page with:
1. The location, with the country
2. 1-5 spot images
3. The host's name
4. A description
5. The price
### View Ratings and Reviews
* As a site visitor or authenticated user, when viewing the home page, I want to see the rating of each spot (average rounded to 1 decimal place).
* As a site visitor or authenticated user, when viewing a spot's details, I want to see the reviews posted for that spot. Starting with the most recent.
* As an authenticated user, if there are no reviews yet, I should see a prompt encouraging me to leave the first review.
* As a site visitor or authenticated user, I want to see the average rating for the spot rounded to the nearest single decimal place, followed by the number of reviews posted for that spot.
### Create a Spot
* As an authenticated user, I want to create a spot to include in the listings.
* As an authenticated user, if I make a mistake while creating a spot, I want useful error messages (a.k.a. validation).
* As an authenticated user, when I successfully create a spot, I want to see its details immediately.
### Post a Review
* As an authenticated user, when viewing a spot's details, I want to leave a review about that spot.
* As an authenticated user, when posting a review, I want to set a star rating from 1 to 5.
* As an authenticated user, when posting a review, if I forgot to enter text or a rating for the message, I want to see a friendly error.
### Manage Spots
* As an authenticated user, I want to be able to view the spots I have posted in one place.
* As an authenticated user, I want to be able to update a spot I posted.
* As an authenticated user, I want to be able to delete a spot I posted.
* As an authenticated user, if I have not posted any spots, I want to see a friendly message.
### Update a Spot
* As an authenticated user, I want to update a spot I created.
### Delete a Spot
* As an authenticated user, I want to delete a spot I created.
* As an authenticated user, I want to be prompted to confirm deleting a spot before it happens.
### Delete a Review
* As an authenticated user, I want to be able to delete a review I posted.

## Frontend Routes
* / 
Landing Page with a display of all spots
* /spots/:id
Details of a specific spot

## State
* Spots: {All: {[id]: spot}, Current: {}, Reviews:{[id]:review}, Users: {}}
* Session: {user:{}} 

## COMPONENTS
* LoginFormModal
* Navigation
* SignUpFormModal
* UserInfoModal
* CreateSpotForm
* DeleteReviewForm
* DeleteSpotModal
* LandingPage
* PostReviewModal
* Spot Details
* SpotManagement
* SpotReviews
* UpdateSpot

## ScreenShots
![image](https://github.com/cparsons9712/ChairBnB/assets/114779120/b35c7228-3830-4049-8ecb-543e4452b51c)
![image](https://github.com/cparsons9712/ChairBnB/assets/114779120/f6c3baab-c01b-4c40-ba8b-9c6a5f0d4c48)
![image](https://github.com/cparsons9712/ChairBnB/assets/114779120/21609b22-952e-463e-8e0a-a56a00479134)
![image](https://github.com/cparsons9712/ChairBnB/assets/114779120/5334edca-2c3c-4f1e-acd3-7a8bc1cb348c)
![image](https://github.com/cparsons9712/ChairBnB/assets/114779120/60dd7eff-f279-4743-b72d-845c5354c2ca)




