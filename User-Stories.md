## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/` page and click on the signup button, a modal should open:
    * I would like to be able to enter my username, and preferred password on a clearly laid out form.
    * I would like to be a confirm password form to ensure that my password is what I expect it to be.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/` page and click on the log in button, a modal should open:
    * I would like to be able to enter my username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass.
   
### Demo User

* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on the `/` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account.

## Solutions

### Create a Solution

* As a logged in user, I want to be able to post new solutions to a problem.
  * When I'm on the `/problems/:problemId` page:
    * I can write and submit a new solution.
      * So that I can share my solution with other users.

### Viewing Solutions

* As a logged in _or_ logged out user, I want to be able to view all user solutions
  * When I'm on the `/problems/:problemId` page:
    * I can view the "recommended" solution, as well as user solutions ordered by vote count.

* As a logged in _or_ logged out user, I want to be able to view a solution's vote count.
  * When I'm on the `/problems/:problemId` page:
    * I can view the vote count of the solution.

### Updating Solutions

* As a logged in user, I want to be able to edit my solution by clicking an Edit button associated with the solution.
  * When I'm on the `/problems/:problemId` page:
    * I can click "Edit" to make permanent changes to the solution I have posted.
      * So that I can fix any errors I made in my solution.

### Deleting Solutions

* As a logged in user, I want to be able to delete my solution by clicking a delete solution button associated with the solution 
  * When I'm on the `/problems/:problemId` page:
    * I can click a "Delete" button to permanently delete the solution I have posted.

## Ratings

### Create a Rating

* As a logged in user, I want to be able to post a new rating to a problem.
  * When I'm on the `/problems/:problemId` page:
    * I can submit a new rating.

### Viewing Ratings

* As a logged in _or_ logged out user, I want to be able to view the average rating for a problem.
  * When I'm on the `/problems/:problemId` page:
    * I can view the average rating for a problem.

### Updating Ratings

* As a logged in user, I want to be able to edit my rating by clicking an Edit button associated with the rating.
  * When I'm on the `/problems/:problemId` page:
    * I can click "Edit" to make permanent changes to the rating I have posted.

### Deleting Rating

* As a logged in user, I want to be able to delete my rating by clicking a delete button associated with the rating.
  * When I'm on the `/problems/:problemId` page:
    * I can click a "Delete" button to permanently delete the rating I have posted.

## Solution Votes

### Create a Vote

* As a logged in user, I want to be able to post a new vote to a solution.
  * When I'm on the `/problems/:problemId` page:
    * I can submit a new vote to a solution for a problem.

### Viewing Votes

* As a logged in _or_ logged out user, I want to be able to view the total votes for a problem's solution, calculated by upvotes - downvotes. 
  * When I'm on the `/problems/:problemId` page:
    * I can view the vote count for a problem's solution.

### Updating Votes

* As a logged in user, I want to be able to edit my vote by clicking the opposite vote button from my previous vote.
  * When I'm on the `/problems/:problemId` page:
    * I can submit a vote changing the previous vote I made. 

### Deleting Votes

* As a logged in user, I want to be able to delete my vote by clicking the vote icon I clicked to either upvote/downvote.
  * When I'm on the `/problems/:problemId` page:
    * I can remove a vote I made. 

## Solved Problems

### Mark Problem as Solved

* As a logged in user, I want to be able to mark a problem as solved.
  * When I'm on the `/` page:
    * I can click a white checkmark icon to mark the problem as solved, changing the icon to green.

### Removing from Solved

* As a logged in user, I want to be able to uncheck a solved problem, removing it from my solved problems.
  * When I'm on the `/` page:
    * I can click a green checkmark icon to remove the problem from my solved problems, changing the icon to white.

### Viewing Solved Problems

* As a logged in user, I want to be able view my progress.
  * When I'm on the `/` page:
    * I can view a progress bar that shows the total amount of problems I've completed out of the total amount of problems available.

## Search

* As a logged in _or_ logged out user, I want to be able to input text into a search bar, and have a dropdown menu display problems that match my input.
  * When I'm on the `/` page:
    * I can input text into a search bar that displays related problems.
    * I can click on a problem from the dropdown menu (not press enter) to navigate to the problem details page.
    * When text is inputted into the search bar that does not match any problem, a "no results found" element is displayed in the dropdown menu.

## Dark Mode/Light Mode

* As a logged in _or_ logged out user, I want to be able to change the theme of the website
  * When I'm on the `/` page:
    * I can toggle between dark mode and light mode.