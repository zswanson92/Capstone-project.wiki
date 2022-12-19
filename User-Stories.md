# Business Pages

## Create Business:
* As a logged in user, I want to be able to create a page for my business.

When I navigate to /business/create:
* I can create and define a new business, with hours of operation, location (mapped), details of the store and images as well.

## Viewing businesses:
* As a logged in or logged out user, I want to be able to view a list of businesses that will vary in organization based on my input

When I'm on /businesses:
* I can see a list of 15 businesses relevant to the search I entered or are close to me by proximity or defined by another search parameter.
* I can click on a business that will take me to a link with the details of the clicked business.

When I'm on /businesses/:businessId:
* Whether or not I'm logged in or logged out I can see the details of a business, including its location on a map
* If I'm logged in I can leave a review of a business
* If I own the business I can delete the business or edit the details of the business

## Deleting a business:
* As a logged in user, I want to be able to delete businesses that I created by pressing a delete button on the business page itself, or from a list of businesses I own related to my user profile.

When I'm on the /businesses/:businessId page:
* I can click "Delete Business" button to permanently delete a business I created
* So I can no longer have representation if my business is no longer an active entitity

## Updating a business:
* As a logged in user, I want to be able to update my businesses that I created by pressing an edit button on the business page itself, or from a list of businesses I own related to my user profile.

When I'm on the /businesses/:businessId page:
* I can click "Edit Business" to permanently alter the information I originally input.
* So I can mistake errors and/or update business operational information or locations potentially.

# Reviews & Ratings

## Create Review:
* As a logged in user, I want to be able to leave reviews on business pages that I do NOT own, to voice my opinion on the services rendered.

When I navigate to /businesses/:businessId:
* I can press a button to create a review that will allow me to enter text into a text area as well as a 1-5 star rating. Upon successful entry I can see the review rendered on the specific page I entered and have the star rating reflect into the average calculated on the business.
* I can optionally add images to my reviews as well.

## Viewing Reviews:
* As a logged in or logged out user I want to be able to see all the reviews left for a specific business, based on it's id.

When I am on /businessses/:businessId:
* I can see several reviews at the top with their star ratings associated to the business.
* If there are more than several reviews I can press an expand button to show more reviews.
* I can see the average star rating on the details page for a business.

## Updating Reviews:
* As a logged in user I want to be able to update a review I can left by navigating to the page where my review was left and pressing edit on the review.

When I am on /businessses/:businessId that has a review that I have left:

* I can click Edit Review to make permanent changes to the review I've given, whether its an update to the text, the image or the star rating, in order to correct typos or UPDATE my overall review based on a return to the given business and a change in services rendered.

## Deleting Reviews: 
* As a logged in user I want to be able to delete a review I left by navigating to the page where my review was left and pressing delete on the review.

When I am on /businessses/:businessId that has a review that I have left:

* I can click the Delete Review button to permanently get rid of that review, and have the average star rating adjust based on the deletion of a specific review. This will enable me to fix mistakes, change my mind, or just create a brand new review with a better time stamp association of my most recent visit without having to manually edit.

