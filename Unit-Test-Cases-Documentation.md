# Unit Test Cases
* https://docs.djangoproject.com/en/1.10/topics/testing/overview/
* https://docs.djangoproject.com/en/1.10/intro/tutorial05/

* Unit Test Cases have only been developed for what has been implemented in Iteration 1. These Unit Test Cases are a template for the automated test scripts that are currently being developed.

## Home Page
* H-UT1 checks for response from server that the webpage has loaded.
* H-UT2 checks all redirects are working correctly to other pages if User is not logged in.
   + Redirect to 'HOME' or 'Stegasaurus' returns home page.
   + Redirect to 'ABOUT' returns about page.
   + Redirect to 'SIGN IN' returns sign-in page.
* H-UT3 checks all redirects are working correctly to other pages if User is logged in.
   + Redirect to 'HOME' or 'Stegasaurus' returns home page.
   + Redirect to 'ABOUT' returns about page.
   + Redirect to 'Profile' returns profile page.
   + Redirect to 'Sign Out' returns home page.

## Sign-in Page
* S-UT1 checks for response from server that the webpage has loaded.
* S-UT2 checks all redirects are working correctly to other pages.
   + Redirect to 'SIGN IN' returns sign-in page.
   + Redirect to 'HOME' or 'Stegasaurus' returns home page.
   + Redirect to 'ABOUT' returns about page.
   + Redirect to 'REGISTER' returns register page
* S-UT3 checks for correct functionality of the username and password fields.
   + Any combination of blank entries displays a 'please fill out this field' message.
   + A valid username and password redirects to the profile page.
   + An invalid username and password displays an error message.
      - A username without an '@steg.com' will display a 'please include an '@' with a domain' message.

## User Profile Page
* P-UT1 checks for response from server that the webpage has loaded.
* P-UT2 checks all redirects are working correctly to other pages.
   + Redirect to 'HOME' or 'Stegasaurus' returns home page.
   + Redirect to 'ABOUT' returns about page.
   + Redirect to 'Profile' returns profile page.
   + Redirect to 'Sign Out' returns home page.

### Display Results
### Table Functionality
### Buttons/Redirection

## New Processing Job Page
### Display Results
### Buttons/Redirection
## Processing/Loading Page
### Display Results
### Processing time
## Job Completion Page
### Display Results
### Buttons/Redirection
## Job-specific Page
### Display Results
### Buttons/Redirection