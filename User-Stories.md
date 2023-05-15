# User Stories

## Users
### Sign Up
  - As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form. 
    - When I'm on the ```/signup``` page:
      - I would like to be to enter my email, username, and preferred password on a clearly laid out form.
      - I would like the website to log me in upon successful completion of the sign-up form.
    - When I enter invalid date and the sign-up form:
      - I would like the website to inform me of the validation I failed to pass, and repopulate the form with my valid entries (except my password).
        - So I can try again without needing to refill the form with the valid data I entered.
### Log in
  - As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    - When I'm on the ```/login``` page:
      - I would like to be able to enter my email or username and password on a clearly laid out form.
      - I would like the website to log me in upon successful completion of the form.
    - When I enter invalid data on the log-up form:
      - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So I can try again without needing to refill the form with the valid data I entered.
    - When I login successfully I want to be redirected to the ```/feed``` page.
### Demo User
  - As a unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    - When I'm on either on the ```/signup``` or ```/login``` pages:
      - I can click the Demo User button to log me in and allow me access as a normal user.
        - So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
  - As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    - While on any page of the site:
      - I can log out of my account and be redirected to the home page.

## Clubs
### Create a Club
  - As a logged in user I want to be able to create a club.
    - When I am on the ```/clubs/new``` page:
      - I want to see a clearly laid out form to create a new club. 
        - I want to be set to club owner when I create a club.
  - As a logged in user I want to be able to request membership to an existing club.
  - As a club owner I want to able able to approve or reject membership request.
  - As a club owner I want to be able to set members to admin.
    - I want admin members to to be able to approve or reject membership request.
### Viewing Clubs
  - As a logged in member I want to see the clubs I am a member of on the ```/feed``` page.
  - As a logged in member I want to see the clubs that are available to join on the ```/feed``` page.
    - I want to be able to request membership to a club from the feed view on the ```/feed``` page.
      - I want to be able to click on a club on the ```/feed``` page and be redirected to the club view on the ```clubs/:clubId``` page.
        - I want to see more details about the club on it club view page
### Updating Clubs
  - As a club owner or club admin I want to be able to update details of a club via a club update form.
    - I can click the edit button from the club owner/admin view of the ```clubs/:clubId``` page  to open the club update form.
      - The club update form should be prepopulated with existing club data.
        - So I only need to change the fields I want to update.
### Deleting Clubs
  - As a club owner I want to be able to delete my club by clicking the a Delete button on the owner view of the ```club/:clubId``` page.
    - I want a conformation modal to ask me if I'm sure I want to delete my club so I don't delete it by mistake.

## Stands
### Creating Stands
  - As a logged in user I want to be able to create a comic stand.
  - When I click the create a stand button I an redirected to ```/stands/new``` page.
    - When on the ```/stands/new``` I see a clearly laid out form to create a new stand.
    - I should be able to add comic characters to my comic stand from the page by clicking a add button.
      - I should be able to remove character to my comic stand by clicking a remove button.
### Viewing Stands
  - As a logged in user I want to see a list of my stands on the ```/feed``` page.
  - As a logged in user I want to see a list the stands by a user on the ```/stands/:userId``` page.
  - As a logged in user I want to see a list of all characters belonging to a stand on the ```/stands/:standId``` page.
### Updating Stands
  - As a stand owner I want to be able to update my stand's details by clicking an edit button on the ```/stands/:standId``` page.
    - As a stand owner I want to be able to add and remove characters from my stand by clicking a button associated with the character to add or remove.
### Deleting a Stand
  - As a stand owner I want to be able to delete a stand by click a delete button on the ```/stands/:standId``` page.
    - I want a conformation modal to ask me if I'm sure I want to delete my stand so I don't delete it by mistake.
 
    