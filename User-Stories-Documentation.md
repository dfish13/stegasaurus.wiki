# User Stories Progress
## As a user, I want to log in to an account that has my user information.
### Client-side Group
* Must develop a log in page for the user to enter their account information, including their email and password
* Must develop an error log in page if the email and password does not match records in the database

### Server-side Group
* Must develop a database to store the emails and passwords of users.
* Must develop back-end support for the log in page and error log in page

### Prototype Group
* Does nothing

### Unit Test Case Group
* Develop step-by-step user implementations with every possible output for every possible input.

** Log-in page has correct input and incorrect input. Incorrect input gives the error log in page. Correct input redirects the user to their account profile.

## As a user, I want to upload my carrier image and my files to be hidden in the image to the application.

### Client-side Group
* Develop an upload page that gives a user interface to submit two images.

** Should include two upload buttons and one submit button.

** Submit button does not become selectable until carrier and hidden message images have been uploaded.

### Server-side Group
* Develop support for the upload page with submit button redirecting to a new page and upload buttons opening a file selection interface.
* Develop support for holding the carrier and hidden message images

### Prototype Group
* Ensure that the images submitted by the user are discovered by the image processing software.

### Unit Test Cases Group
* Ensure that two files can be uploaded to the page.
* Ensure that the submit button does not become selectable until both files are submitted and are valid png formats.

## As  a  user,  I  want  to  see  the  results  of  my  encrypted  message  if  image processing was successful, and an error message if it was not successful.
### Client-side Group
* Develop a processing/loading page that runs until the image processing software has completed executing.
* Develop a results page that displays the original two images and third processed image.

### Server-side Group
* Develop database support for the newly processed image in the user's profile.
* Develop support for the loading page and results page.

### Prototype Group
* Develop the image processing software to be used 'behind-the-scenes' during the loading page.
* Ensure correct output of three images for the results page.

### Unit Test Cases Group
* Ensure no timeout or error messages while the loading page is running.
* Check that three images are output if the process was successful.
* Check that an error message is displayed on the results page if the image processing was unsuccessful.

## As a user, I want to be able to save and access at a later date my steganographic images.

### Client-side Group
* Develop a user profile page that displays a list of selectable processing jobs. The page should have a button to start a new processing job. Each entry should have a delete option to delete the processing job entry.
* Develop a processed job-specific page that displays all three images, with a date and time of completion. The page should have a button to return to the user profile page.

### Server-side Group
* Develop a table of user profile processing jobs that can be selected in the user profile page.
* Develop database support for each job and its corresponding images.

### Prototype Group
* Do nothing

### Unit Test Cases Group
* Ensure that the table displays correctly if the user has processed jobs, and displays a 'no jobs' notification if the user has not processed jobs.
* Ensure there is a link on each table entry that goes to a new job-specific page.
* Ensure the job-specific page displays all three images correctly, and that there is a 'return to profile' button.