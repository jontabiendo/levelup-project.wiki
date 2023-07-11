# Users

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, first name, last name, phone number and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a landing page.
      * So that I can easily log out to keep my information secure.

# To-do-Lists

## Get logged-in users list

* A logged in user can view their tracked personal and team to do lists
  * When on the `my-to-do-lists` page:
    * I want to see all my lists that I've created, or prompt me to make a new one if I don't have any
    * Clicking on each list opens up the list in a modal where I can edit and mark up the list
    * I also have a button to delete the list
  * I also want to be able to filter my lists by category and/or team

## POST list

* A logged in user can create a new personal list
  * This list can be given:
    * Title    
    * Category
    * Initial tasks
    * Priority
* When on the team's page, a logged in user can create a team todo-list
  * This list tracks who completed which task

## PUT list

* A logged in user can make changes to their personal list
  * Title
  * Category
  * Check completed tasks or uncheck incomplete tasks
  * Priority
  * Remove tasks from list
  * Edit tasks on the list
  * Mark list as complete

## DELETE list

* A logged in user can delete only their own lists

# Tasks

## GET tasks

* A logged in user can view tasks associated to their personal lists and lists of teams they are part of

## POST tasks

* A logged in user can create new tasks and add them to the list they are currently viewing

## PUT tasks

* A logged in user can edit task descriptions and priority as well as mark tasks complete/incomplete to the list they are viewing

## DELETE tasks

* A logged in user can delete tasks from the list they are viewing if they own they list

# Teams

## GET users teams

* A logged in user can look at all of the teams they are a part of

## POST teams  

* A logged in user can create a new team and invite/approve members to join

## PUT teams

* A logged in user can edit teams that they own/created
  * They can remove members from the team

## DELETE teams

* A logged in user can delete teams that they own/created

