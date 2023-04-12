# Smoke Tests

## TC_001: Main functionality checking

### Test Data

Email = MehBruh11@service.domain\
Password = Secret123$

### Steps

| Step | Step Details                                                 |                                        Expected Results                                        | Actual Results | Results |
|------|--------------------------------------------------------------|:----------------------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page                                        | Site should open                                                                               | As Expected    | Pass    |
| 2    | Click on the 'Log in' button                                 | The login page should open                                                                     | As Expected    | Pass    |
| 3    | Enter Email and Password                                     | The entered data should display in the fields                                                  | As Expected    | Pass    |
| 4    | Click on the 'Log in' button                                 | The user is logged in. The home page should open.                                              | As Expected    | Pass    |
| 5    | Click on the 'Search' button                                 | The search page should open. The list of establishments should display.                        | As Expected    | Pass    |
| 6    | Click on the 'Discover' button for the first restaurant      | The page with the establishment's information should open.                                     | As Expected    | Pass    |
| 7    | Click on the next date from the current date in the calendar | The next date from the current date should be selected.                                        | As Expected    | Pass    |
| 8    | Click on the first possible time slot                        | The first time slot should be selected.                                                        | As Expected    | Pass    |
| 9    | Click on the 'Book' button                                   | The table should be booked. The page with the establishment's information should be displayed. | As Expected    | Pass    |
| 10   | Click on the 'Account' button                                | The profile page should open. Booking should be displayed in the Users Bookings                | As Expected    | Pass    |


# Log in Module

## TC_LOGIN_001: Login with a valid username and a valid password

### Test Data

Email = MehBruh11@service.domain\
Password = Secret123$

### Steps

| Step | Step Details                  |                  Expected Results                 | Actual Results | Results |
|------|-------------------------------|:-------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page         | Site should open                                  | As Expected    | Pass    |
| 2    | Click on the 'Log in' button  | The login page should open                        | As Expected    | Pass    |
| 3    | Enter Email and Password      | The entered data should display in the fields     | As Expected    | Pass    |
| 4    | Click on the 'Log in' button  | The user is logged in. The home page should open. | As Expected    | Pass    |

## TC_LOGIN_002: Login with a valid username and an invalid password

### Test Data

Email = MehBruh11@service.domain\
Password = Secret123

### Steps

| Step | Step Details                  |                                              Expected Results                                              | Actual Results | Results |
|------|-------------------------------|:----------------------------------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page         | Site should open                                                                                           | As Expected    | Pass    |
| 2    | Click on the 'Log in' button  | The login page should open                                                                                 | As Expected    | Pass    |
| 3    | Enter Email and Password      | The entered data should display in the fields                                                              | As Expected    | Pass    |
| 4    | Click on the 'Log in' button  | The user is not logged in. A warning message "Authentication failed. Wrong Username or Password" is shown. | As Expected    | Pass    |


## TC_LOGIN_003: Login with a valid username and a blank password

### Test Data

Email = MehBruh11@service.domain\
Password = ''

### Steps

| Step | Step Details                     |                                 Expected Results                                | Actual Results | Results |
|------|----------------------------------|:-------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page            | Site should open                                                                | As Expected    | Pass    |
| 2    | Click on the 'Log in' button     | The login page should open                                                      | As Expected    | Pass    |
| 3    | Enter Email and Password         | The entered data should display in the fields                                   | As Expected    | Pass    |
| 4    | Click outside the password field | A warning message "Password is required" is displayed below the password field. | As Expected    | Pass    |
| 5    | Click on the 'Log in' button     | The user is not logged in. The 'Log in' button is not active.                   | As Expected    | Pass    |


## TC_LOGIN_004: Redirect to the Sign Up page

### Steps

| Step | Step Details                  |              Expected Results              |                                                          Actual Results                                                         | Results |
|------|-------------------------------|:------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page         | Site should open                           | As Expected                                                                                                                     | Pass    |
| 2    | Click on the 'Log in' button  | The login page should open                 | As Expected                                                                                                                     | Pass    |
| 3    | Click on the 'Sign up' button | The user is redirected to the Sign Up page | The user is not redirected to the Sign Up page. A warning message "Authentication failed. Wrong Username or Password" is shown. | Fail    |


## TC_LOGIN_005: Redirect to the Forgot Password page

### Steps

| Step | Step Details                  |                  Expected Results                  | Actual Results | Results |
|------|-------------------------------|:--------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page         | Site should open                                   | As Expected    | Pass    |
| 2    | Click on the 'Log in' button  | The login page should open                         | As Expected    | Pass    |
| 3    | Click 'Forgot password?'      | The user is redirected to the Forgot Password page | As Expected    | Pass    |


# Sign up Module

## TC_SIGNUP_001: Sign up with an invalid password

### Test Data

Name = Test\
Surname = Test\
Email = name@service.domain\
Password = Secret\
Confirm password = Secret

### Steps

| Step | Step Details                                              |                                                           Expected Results                                                          |                                                              Actual Results                                                              | Results |
|------|-----------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                     | Site should open                                                                                                                    | As Expected                                                                                                                              | Pass    |
| 2    | Click on the 'Sign up' button                             | The registration page should open                                                                                                   | As Expected                                                                                                                              | Pass    |
| 3    | Enter Name, Surname, Email, Password and Confirm password | The entered data should display in the fields                                                                                       | As Expected                                                                                                                              | Pass    |
| 4    | Click on the 'Sign up' button                             | The user is not signed up. A warning message "Password requires digit" is displayed below the password and confirm password fields. | The user is not signed up. A warning message "Password requires digit" is  NOT displayed below the password and confirm password fields. | Fail    |


## TC_SIGNUP_002: Sign up with an existing email

### Test Data

Name = Test\
Surname = Test\
Email = MehBruh11@service.domain\
Password = Secret123$\
Confirm password = Secret123$

### Steps

| Step | Step Details                                              |                                             Expected Results                                            |                                                Actual Results                                               | Results |
|------|-----------------------------------------------------------|:-------------------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                     | Site should open                                                                                        | As Expected                                                                                                 | Pass    |
| 2    | Click on the 'Sign up' button                             | The registration page should open                                                                       | As Expected                                                                                                 | Pass    |
| 3    | Enter Name, Surname, Email, Password and Confirm password | The entered data should display in the fields                                                           | As Expected                                                                                                 | Pass    |
| 4    | Click on the 'Sign up' button                             | The user is not signed up. A warning message "Email already exists" is displayed below the email field. | The user is not signed up. A warning message "Email already exists" is NOT displayed below the email field. | Fail    |


## TC_SIGNUP_003: Sign up with a mismatched password and a password confirmation

### Test Data

Password = Secret123$\
Confirm password = Secret123

### Steps

| Step | Step Details                                              |                                            Expected Results                                           |     Actual Results    | Results |
|------|-----------------------------------------------------------|:-----------------------------------------------------------------------------------------------------:|:---------------------:|:-------:|
| 1    | Navigate to home page                                     | Site should open                                                                                      | As Expected           | Pass    |
| 2    | Click on the 'Sign up' button                             | The registration page should open                                                                     | As Expected           | Pass    |
| 3    | Enter Name, Surname, Email, Password and Confirm password | The entered data should display in the fields                                                         | As Expected           | Pass    |
| 4    | Click on the 'Sign up' button                             | The user is not signed up. A warning message "Password & Confirm Password do not match" is displayed. | The user is signed up | Fail    |


## TC_SIGNUP_004: Sign up without Name and Surname

### Steps

| Step | Step Details                               |                                              Expected Results                                             |     Actual Results    | Results |
|------|--------------------------------------------|:---------------------------------------------------------------------------------------------------------:|:---------------------:|:-------:|
| 1    | Navigate to home page                      | Site should open                                                                                          | As Expected           | Pass    |
| 2    | Click on the 'Sign up' button              | The registration page should open                                                                         | As Expected           | Pass    |
| 3    | Enter Email, Password and Confirm password | The entered data should display in the fields                                                             | As Expected           | Pass    |
| 4    | Click on the 'Sign up' button              | The user is not signed up. The warning messages "Enter your name" and "Enter your surname" are displayed. | The user is signed up | Fail    |


# Forgot Password Module

## TC_FP_001: Send recovery link to the unregistered email

### Test Data

Email = name1@service.domain

### Steps

| Step | Step Details                 |                                Expected Results                               | Actual Results | Results |
|------|------------------------------|:-----------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page        | Site should open                                                              | As Expected    | Pass    |
| 2    | Click on the 'Log in' button | The login page should open                                                    | As Expected    | Pass    |
| 3    | Click 'Forgot password?'     | The Forgot Password page should open                                          | As Expected    | Pass    |
| 4    | Enter Email                  | The entered data should display in the field                                  | As Expected    | Pass    |
| 5    | Click on the 'Send' button   | The message is not sent to email. A warning message "Invalid email" is shown. | As Expected    | Pass    |


## TC_FP_002: Send recovery link to the registered email

### Test Data

Email = MehBruh11@service.domain

### Steps

| Step | Step Details                 |               Expected Results               |                                          Actual Results                                          | Results |
|------|------------------------------|:--------------------------------------------:|:------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page        | Site should open                             | As Expected                                                                                      | Pass    |
| 2    | Click on the 'Log in' button | The login page should open                   | As Expected                                                                                      | Pass    |
| 3    | Click 'Forgot password?'     | The Forgot Password page should open         | As Expected                                                                                      | Pass    |
| 4    | Enter Email                  | The entered data should display in the field | As Expected                                                                                      | Pass    |
| 5    | Click on the 'Send' button   | The message is sent to email.                | The message is not sent to email. A warning message "The server encountered an error!" is shown. | Fail    |


# Edit Profile Module

## TC_PROFILE_001: Edit profile with the valide date of birth

### Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Date = 3/3/2000

### Steps

| Step | Step Details                       |                  Expected Results                 | Actual Results | Results |
|------|------------------------------------|:-------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page              | Site should open                                  | As Expected    | Pass    |
| 2    | Click on the 'Log in' button       | The login page should open                        | As Expected    | Pass    |
| 3    | Enter Email and Password           | The entered data should display in the fields     | As Expected    | Pass    |
| 4    | Click on the 'Log in' button       | The user is logged in. The home page should open. | As Expected    | Pass    |
| 5    | Click on the account button        | The account page should open                      | As Expected    | Pass    |
| 6    | Click on the 'Edit Profile' button | Date and Location fields are editable             | As Expected    | Pass    |
| 7    | Enter Date                         | The entered data should display in the field      | As Expected    | Pass    |
| 8    | Click on the 'Save' button         | The date field is updated                         | As Expected    | Pass    |


## TC_PROFILE_002: Edit profile with the invalide date of birth

### Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Date = 3/3/2024

### Steps

| Step | Step Details                       |                              Expected Results                             |       Actual Results       | Results |
|------|------------------------------------|:-------------------------------------------------------------------------:|:--------------------------:|:-------:|
| 1    | Navigate to home page              | Site should open                                                          | As Expected                | Pass    |
| 2    | Click on the 'Log in' button       | The login page should open                                                | As Expected                | Pass    |
| 3    | Enter Email and Password           | The entered data should display in the fields                             | As Expected                | Pass    |
| 4    | Click on the 'Log in' button       | The user is logged in. The home page should open.                         | As Expected                | Pass    |
| 5    | Click on the account button        | The account page should open                                              | As Expected                | Pass    |
| 6    | Click on the 'Edit Profile' button | Date and Location fields are editable                                     | As Expected                | Pass    |
| 7    | Enter Date                         | The entered data should display in the field                              | As Expected                | Pass    |
| 8    | Click on the 'Save' button         | The date field is not updated. A warning message "Invalid date" is shown. | The date field is updated. | Fail    |


## TC_PROFILE_003: Edit profile with the correct location

### Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Location = Lviv

### Steps

| Step | Step Details                       |                  Expected Results                 | Actual Results | Results |
|------|------------------------------------|:-------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page              | Site should open                                  | As Expected    | Pass    |
| 2    | Click on the 'Log in' button       | The login page should open                        | As Expected    | Pass    |
| 3    | Enter Email and Password           | The entered data should display in the fields     | As Expected    | Pass    |
| 4    | Click on the 'Log in' button       | The user is logged in. The home page should open. | As Expected    | Pass    |
| 5    | Click on the account button        | The account page should open                      | As Expected    | Pass    |
| 6    | Click on the 'Edit Profile' button | Date and Location fields are editable             | As Expected    | Pass    |
| 7    | Enter Location                     | The entered data should display in the field      | As Expected    | Pass    |
| 8    | Click on the 'Save' button         | The location field is updated                     | As Expected    | Pass    |


## TC_PROFILE_004: Edit profile with the incorrect location

### Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Location = 123

### Steps

| Step | Step Details                       |                                   Expected Results                                  |         Actual Results         | Results |
|------|------------------------------------|:-----------------------------------------------------------------------------------:|:------------------------------:|:-------:|
| 1    | Navigate to home page              | Site should open                                                                    | As Expected                    | Pass    |
| 2    | Click on the 'Log in' button       | The login page should open                                                          | As Expected                    | Pass    |
| 3    | Enter Email and Password           | The entered data should display in the fields                                       | As Expected                    | Pass    |
| 4    | Click on the 'Log in' button       | The user is logged in. The home page should open.                                   | As Expected                    | Pass    |
| 5    | Click on the account button        | The account page should open                                                        | As Expected                    | Pass    |
| 6    | Click on the 'Edit Profile' button | Date and Location fields are editable                                               | As Expected                    | Pass    |
| 7    | Enter Location                     | The entered data should display in the field                                        | As Expected                    | Pass    |
| 8    | Click on the 'Save' button         | The location field is not updated. A warning message "Incorrect location" is shown. | The location field is updated. | Fail    |


# Search Module

## TC_SEARCH_001: Search for the desired restaurant

### Test Data

Restaurant Name = Teddy

### Steps

| Step | Step Details                                  |                                 Expected Results                                 | Actual Results | Results |
|------|-----------------------------------------------|:--------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page                         | Site should open                                                                 | As Expected    | Pass    |
| 2    | Enter the Restaurant Name in the search field | The entered data should display in the field                                     | As Expected    | Pass    |
| 3    | Click on the 'Search' button                  | The search page opens. A list of restaurants with the desired name is displayed. | As Expected    | Pass    |


# Filters Module

## TC_FILTERS_001: Select restaurants by cuisine

### Test Data

Cuisines = International\
Cuisines = Polish

### Steps

| Step | Step Details                        |                      Expected Results                      | Actual Results | Results |
|------|-------------------------------------|:----------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page               | Site should open                                           | As Expected    | Pass    |
| 2    | Click on the 'Search' button        | The search page opens. A list of restaurants is displayed. | As Expected    | Pass    |
| 3    | Select cuisines                     | The certain cuisines is selected                           | As Expected    | Pass    |
| 4    | Click on the 'Apply filters' button | A list of restaurants with desired cuisines is shown       | As Expected    | Pass    |


## TC_FILTERS_002: Select restaurants by review rating

### Test Data

Min = 5\
Max= 5 

### Steps

| Step | Step Details                                              |                      Expected Results                      | Actual Results | Results |
|------|-----------------------------------------------------------|:----------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page                                     | Site should open                                           | As Expected    | Pass    |
| 2    | Click on the 'Search' button                              | The search page opens. A list of restaurants is displayed. | As Expected    | Pass    |
| 3    | Set minimum rating with Min. Set maximum rating with Max. | Review rating is set for the slide bar                     | As Expected    | Pass    |
| 4    | Click on the 'Apply filters' button                       | A list of restaurants with desired rating is shown         | As Expected    | Pass    |


## TC_FILTERS_003: Select restaurants by cuisine

### Test Data

Cuisines = International\
Cuisines = Polish

### Steps

| Step | Step Details                        |                      Expected Results                      | Actual Results | Results |
|------|-------------------------------------|:----------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page               | Site should open                                           | As Expected    | Pass    |
| 2    | Click on the 'Search' button        | The search page opens. A list of restaurants is displayed. | As Expected    | Pass    |
| 3    | Select cuisines                     | The certain cuisines is selected                           | As Expected    | Pass    |
| 4    | Click on the 'Apply filters' button | A list of restaurants with desired cuisines is shown       | As Expected    | Pass    |
| 5    | Click on the 'Reset filters' button | Filters are reset. A list of restaurants is shown.         | As Expected    | Pass    |
