# Unit Test Cases
* https://docs.djangoproject.com/en/1.10/topics/testing/overview/
* https://docs.djangoproject.com/en/1.10/intro/tutorial05/

* Unit Test Cases have only been developed for what has been implemented in Iteration 1. These Unit Test Cases are a template for the automated test scripts still currently being developed.

## Home Page
* UT1 checks for response from server that the webpage has loaded
* UT2 checks all redirects are working correctly to other pages if User is not logged in.
   + Redirect to 'HOME' or 'Stegasaurus' returns home page
   + Redirect to 'ABOUT' returns about page
   + Redirect to 'SIGN IN' returns signin page
* UT3 checks all redirects are working correctly to other pages if User is logged in.
   + Redirect to 'HOME' or 'Stegasaurus' returns home page
   + Redirect to 'ABOUT' returns about page
   + Redirect to 'Profile' returns profile page
   + Redirect to 'Sign Out' returns home page 

## Log-in Page
* Unit test checks 
### Invalid Log-in Display
## New Processing Job Page
### Display Results
### Buttons/Redirection
## Processing/Loading Page
### Display Results
### Processing time
## Job Completion Page
### Display Results
### Buttons/Redirection
## User Profile Page
### Display Results
### Table Functionality
### Buttons/Redirection
## Job-specific Page
### Display Results
### Buttons/Redirection