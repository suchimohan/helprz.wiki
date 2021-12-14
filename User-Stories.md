### Replace Default ReadMe and Favicon
As a developer will replace 
- Readme located at the root of the project with info about the project Helprz.  
- Favicon from the default icon provided in the project starter. 

### Sign-Up
A new user should be able to create an account via a sign-up form
- A link in the nav bar will direct to Sign Up form (only when not already logged in)
- After filling out the form and clicking on Submit button an account is created. 
- The new user will be redirected to homepage displaying Account Button in the nav bar (which on click would display the user details page) indicating that the account has been created and user is logged in. 
- Any errors while validating the given information would be rendered on top of the page 

### Log-in
A registered user should to be able to login via the log-in page
- A link in the nav bar will direct to Log In page (only when not already logged in)
- A DemoUser button will be available in the Log In page for the users to check out the application without signing up. 
- After filling out the form with username and password and clicking on Login button  or on clicking on the DemoUser button the user is logged in.  
- The new user will be redirected to homepage displaying Account Button in the nav bar (which on click would display the user details page) indicating that the account has been created and user is logged in. 
- Any errors while validating the given information would be rendered on top of the page 

### Log-Out
A logged in user should be able to log out 
- A button in the nav bar will Log out the users redirecting to splash landing page (only when already logged in)

### Splash landing page 
All users should see things below in order to use the website:
- NavBar with signup / log in links
- Search bar to search for tasks
- List of popular tasks 
- List of cities available
- Featured taskers 

### HomePage
All logged in users should see the below details in this page:
- NavBar with Account button (which on click would display the user details page), Become a tasker Button (which on click would display a form to become a tasker) and log out button
- Search bar to search for tasks
- List of popular tasks

### Choose a task
All users can choose a task 
- By either searching on the search bar which has a list of suggestions or by clicking on the popular tasks button 
- On choosing the task the user would be directed to task details page. 

### Provide task details
All users will fill and submit a form with their zip code and elaborating on their task
- The form contains the below fields:
     - [ ] Zip Code
     - [ ] Task Options
     - [ ] TELL US THE DETAILS OF YOUR TASK
- On clicking the submit button if the user is not logged in
  - [ ] will be redirected to the Log In page
- On clicking the submit button if the user is logged in
  - [ ] will be directed to the page where the users can see the available taskers and their price. The user are allowed to choose the desired tasker.

### Select tasker price & confirm
Logged in users will be allowed to view and choose the taskers from available options
- Browsing Taskers and Prices Page
  - This page will show the below details:
     - [ ] List of tabs for taskers displaying their name, price per hour to hire them, a short description about them and a button to choose them
  - Also will display some filtering options for the available Taskers. 
- On selecting a particular Tasker the user will be shown a pop up modal to select a specific date and time and confirm button will be displayed. 
- On clicking the confirm button the user will be redirected to My tasks page and the details of their booking will be shown here.

### Account Page
A logged in user can view their details in this page
- distinction between normal user and tasker will be highlighted with a badge
- Button to access My tasks page will be displayed here. 

### My tasks Page
A logged in user can view their booking details in this page
- Will be allowed to edit or cancel their booking in this page 
- Also can view their past bookings
- On clicking the edit button to change a booked task, a pop up modal to choose a different date and time will be shown. 

### Become a Tasker
Logged in Users can click the "Become a Tasker" button in the nav bar and fill out a form to become a tasker.
- The form contains the below fields:
     - [ ] Task Name
     - [ ] Description
     - [ ] Years of experience
     - [ ] Zip code
     - [ ] Price Per Hour
- On clicking the submit button the user will be redirected to Tasker profile page
- The users should be able to edit his details and delete his tasker account in this page. 
- The user will be distinguished in the Account Page with a Tasker Badge.  

## Bonus Feature
### Reviews and Ratings for Taskers
- All reviews will be displayed in the Tasker Profile Page.
- If the review belong to a particular user they will be allowed to edit and delete them.
- Also users can post review in the Tasker Profile Page using a form display