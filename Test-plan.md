# Test Case 1 - [Check source](https://github.com/theFaustus/cbs-cucumba/blob/master/src/test/resources/FeatureFiles/userLogin.feature):
***
### Feature to be tested: 
Log in of user
### Description: 
This feature is about verifying the log in of users based on registration, username and password.
### Scenario: 

1.     Navigate to the login page
 
**Expected:** Be on the login page

2.     Complete all the fields of the login form

**Expected:** All the fields are filled in

3.     Click the login button

**Expected:** User is logged in

# Test Case 2 - [Check source](https://github.com/theFaustus/cbs-cucumba/blob/master/src/test/resources/FeatureFiles/userRegistration.feature):
***
### Feature to be tested: 
Registration of the user
### Description: 
This feature is about verifying the registration of users
### Scenario: 

1.     Navigate to the register page
 
**Expected:** Be on the register page

2.     Complete  all the fields of the register form

**Expected:** All the fields are filled in

3.     Click the sign up button

**Expected:** User is registered and sees successful registration message

# Test Case 3 - [Check source](https://github.com/theFaustus/cbs-cucumba/blob/master/src/test/resources/FeatureFiles/viewMovies.feature):
***
### Feature to be tested: 
Overview of movies
### Description: 
This feature is about verifying the displaying of movies
### Scenario: 
**Background:** User is logged in

1.     Navigate to the home page
 
**Expected:** Be on the home page

2.     Click on the board icon

**Expected:** Page switches to board and user sees the movies


# Test Case 4 - [Check source](https://github.com/theFaustus/cbs-cucumba/blob/master/src/test/resources/FeatureFiles/adminViewUsers.feature):
***
### Feature to be tested: 
Display of users on admin page
### Description: 
This feature is about verifying the displaying of users for admin
### Scenario: 
**Background:** User is logged in as administrator

1.     Navigate to the home page
 
**Expected:** Be on the home page

2.     Click on the dashboard

**Expected:** Sees the dashboard

3.     Click the users tab

**Expected:** Sees the users

# Test Case 5 - [Check source](https://github.com/theFaustus/cbs-cucumba/blob/master/src/test/resources/FeatureFiles/adminLogin.feature):
***
### Feature to be tested: 
Log in of the user as an administrator
### Description: 
This feature is about verifying the log in of the user with admin privileges
### Scenario: 

1.     Navigate to the login page
 
**Expected:** Be on the login page

2.     Complete the requested fields, but with administrator credentials

**Expected:** Fields are filled in

3.     Click the login button

**Expected:** User is logged in as an administrator