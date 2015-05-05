# About API

API holds all of the PHP code that the website uses including the APIs we integrated (linkedIn and GroupMe) as well as the datatables wrap. Most of our code is located in index.php.

### Register

The Register function takes in all relevant information in POST and creates a user in our database with the given information. The password the user inputs will be hashed and stored for security.

### Login

The Login function will create a SESSION with the user that has signed in. Hashing the password that the user inputs and checking it against the one stored in the database.

### Logout

The Logout function destroys the SESSION that was previously created by a user and returns them to the home page without a SESSION.

### Search Filters

The Search Filters create mySQL queries to filter the search that the user has input to create a list of specified research opportunities.

### Resume 

The Resume functions (add, delete, and access) allow the user to place their resume in PDF form into the database to be given to professors during the application process.

### Research Op

The Research Op functions allow for the creation of research opportunities. Rather than being able to delete them, they will be able to set a date that applications will no longer be accepted and it will become inactive in the database.



