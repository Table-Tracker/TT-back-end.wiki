# Smoke Tests

## TC_001: Main functionality checking

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$

## Steps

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

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$

## Steps

| Step | Step Details                  |                  Expected Results                 | Actual Results | Results |
|------|-------------------------------|:-------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page         | Site should open                                  | As Expected    | Pass    |
| 2    | Click on the 'Log in' button  | The login page should open                        | As Expected    | Pass    |
| 3    | Enter Email and Password      | The entered data should display in the fields     | As Expected    | Pass    |
| 4    | Click on the 'Log in' button  | The user is logged in. The home page should open. | As Expected    | Pass    |

## TC_LOGIN_002: Login with a valid username and an invalid password

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123

## Steps

| Step | Step Details                  |                                              Expected Results                                              | Actual Results | Results |
|------|-------------------------------|:----------------------------------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page         | Site should open                                                                                           | As Expected    | Pass    |
| 2    | Click on the 'Log in' button  | The login page should open                                                                                 | As Expected    | Pass    |
| 3    | Enter Email and Password      | The entered data should display in the fields                                                              | As Expected    | Pass    |
| 4    | Click on the 'Log in' button  | The user is not logged in. A warning message "Authentication failed. Wrong Username or Password" is shown. | As Expected    | Pass    |

## TC_LOGIN_003: Login with a valid username and a blank password

## Test Data

Email = MehBruh11@service.domain\
Password = ''

## Steps

| Step | Step Details                     |                                 Expected Results                                | Actual Results | Results |
|------|----------------------------------|:-------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page            | Site should open                                                                | As Expected    | Pass    |
| 2    | Click on the 'Log in' button     | The login page should open                                                      | As Expected    | Pass    |
| 3    | Enter Email and Password         | The entered data should display in the fields                                   | As Expected    | Pass    |
| 4    | Click outside the password field | A warning message "Password is required" is displayed below the password field. | As Expected    | Pass    |
| 5    | Click on the 'Log in' button     | The user is not logged in. The 'Log in' button is not active.                   | As Expected    | Pass    |


## TC_LOGIN_004: Login with a blank username

## Test Data

Email = ''\
Password = Secret123$

## Steps

| Step | Step Details                 | Expected Results                                                                                                         | Actual Results | Results |
|------|------------------------------|--------------------------------------------------------------------------------------------------------------------------|----------------|---------|
| 1    | Navigate to home page        | Site should open                                                                                                         | As Expected    | Pass    |
| 2    | Click on the 'Log in' button | The login page should open                                                                                               | As Expected    | Pass    |
| 3    | Enter Email and Password     | The entered data should display in the fields. A warning message "Email is required" is displayed below the email field. | As Expected    | Pass    |
| 4    | Click on the 'Log in' button | The user is not logged in. The 'Log in' button is not active.                                                            | As Expected    | Pass    |


## TC_LOGIN_005: Login with a blank username and a password

## Test Data

Email = ''\
Password = ''

## Steps

| Step | Step Details                     | Expected Results                                                                                                         | Actual Results | Results |
|------|----------------------------------|--------------------------------------------------------------------------------------------------------------------------|----------------|---------|
| 1    | Navigate to home page            | Site should open                                                                                                         | As Expected    | Pass    |
| 2    | Click on the 'Log in' button     | The login page should open                                                                                               | As Expected    | Pass    |
| 3    | Enter Email and Password         | The entered data should display in the fields. A warning message "Email is required" is displayed below the email field. | As Expected    | Pass    |
| 4    | Click outside the password field | A warning message "Password is required" is displayed below the password field.                                          | As Expected    | Pass    |
| 5    | Click on the 'Log in' button     | The user is not logged in. The 'Log in' button is not active.                                                            | As Expected    | Pass    |


## TC_LOGIN_006: Login with an unregistrated username

## Test Data

Email = unregistrated@service.domain\
Password = Secret123$

## Steps

| Step | Step Details                  |                                              Expected Results                                              | Actual Results | Results |
|------|-------------------------------|:----------------------------------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page         | Site should open                                                                                           | As Expected    | Pass    |
| 2    | Click on the 'Log in' button  | The login page should open                                                                                 | As Expected    | Pass    |
| 3    | Enter Email and Password      | The entered data should display in the fields                                                              | As Expected    | Pass    |
| 4    | Click on the 'Log in' button  | The user is not logged in. A warning message "Authentication failed. Wrong Username or Password" is shown. | As Expected    | Pass    |


## TC_LOGIN_007: Login with an invalid username

## Test Data

Email = MehBruh11\
Password = Secret123$

## Steps

| Step | Step Details                 | Expected Results                                                                                             | Actual Results | Results |
|------|------------------------------|--------------------------------------------------------------------------------------------------------------|----------------|---------|
| 1    | Navigate to home page        | Site should open                                                                                             | As Expected    | Pass    |
| 2    | Click on the 'Log in' button | The login page should open                                                                                   | As Expected    | Pass    |
| 3    | Enter Email and Password     | The entered data should display in the fields. The border color of the email field should be changed to red. | As Expected    | Pass    |
| 4    | Click on the 'Log in' button | The user is not logged in. The 'Log in' button is not active.                                                | As Expected    | Pass    |


## TC_LOGIN_008: Redirect to the Sign Up page

## Steps

| Step | Step Details                  |              Expected Results              |                                                          Actual Results                                                         | Results |
|------|-------------------------------|:------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page         | Site should open                           | As Expected                                                                                                                     | Pass    |
| 2    | Click on the 'Log in' button  | The login page should open                 | As Expected                                                                                                                     | Pass    |
| 3    | Click on the 'Sign up' button | The user is redirected to the Sign Up page | The user is not redirected to the Sign Up page. A warning message "Authentication failed. Wrong Username or Password" is shown. | Fail    |


## TC_LOGIN_009: Redirect to the Forgot Password page

## Steps

| Step | Step Details                  |                  Expected Results                  | Actual Results | Results |
|------|-------------------------------|:--------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page         | Site should open                                   | As Expected    | Pass    |
| 2    | Click on the 'Log in' button  | The login page should open                         | As Expected    | Pass    |
| 3    | Click 'Forgot password?'      | The user is redirected to the Forgot Password page | As Expected    | Pass    |


# Sign up Module

## TC_SIGNUP_001: Sign up with an invalid password with only strings

## Test Data

Name = Test\
Surname = Test\
Email = name@service.domain\
Password = Secret\
Confirm password = Secret

## Steps

| Step | Step Details                                              |                                                           Expected Results                                                          |                                                              Actual Results                                                              | Results |
|------|-----------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                     | Site should open                                                                                                                    | As Expected                                                                                                                              | Pass    |
| 2    | Click on the 'Sign up' button                             | The registration page should open                                                                                                   | As Expected                                                                                                                              | Pass    |
| 3    | Enter Name, Surname, Email, Password and Confirm password | The entered data should display in the fields                                                                                       | As Expected                                                                                                                              | Pass    |
| 4    | Click on the 'Sign up' button                             | The user is not signed up. A warning message "Password requires digit" is displayed below the password and confirm password fields. | The user is not signed up. A warning message "Password requires digit" is  NOT displayed below the password and confirm password fields. | Fail    |

## TC_SIGNUP_002: Sign up with an invalid password with only numbers

## Test Data

Name = Test\
Surname = Test\
Email = name@service.domain\
Password = 123456\
Confirm password = 123456

## Steps

| Step | Step Details                                              | Expected Results                                                                                                                                                          | Actual Results                                                                                                                                                                | Results |
|------|-----------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| 1    | Navigate to home page                                     | Site should open                                                                                                                                                          | As Expected                                                                                                                                                                   | Pass    |
| 2    | Click on the 'Sign up' button                             | The registration page should open                                                                                                                                         | As Expected                                                                                                                                                                   | Pass    |
| 3    | Enter Name, Surname, Email, Password and Confirm password | The entered data should display in the fields                                                                                                                             | As Expected                                                                                                                                                                   | Pass    |
| 4    | Click on the 'Sign up' button                             | The user is not signed up. Warning messages "Password requires uppercase" and "Password requires lowercase" are displayed below the password and confirm password fields. | The user is not signed up. Warning messages "Password requires uppercase" and "Password requires lowercase" are NOT displayed below the password and confirm password fields. | Fail    |

## TC_SIGNUP_003: Sign up with an invalid password with only special characters

## Test Data

Name = Test\
Surname = Test\
Email = name@service.domain\
Password = @@@@@@\
Confirm password = @@@@@@

## Steps

| Step | Step Details                                              | Expected Results                                                                                                                                                                                      | Actual Results                                                                                                                                                                                            | Results |
|------|-----------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| 1    | Navigate to home page                                     | Site should open                                                                                                                                                                                      | As Expected                                                                                                                                                                                               | Pass    |
| 2    | Click on the 'Sign up' button                             | The registration page should open                                                                                                                                                                     | As Expected                                                                                                                                                                                               | Pass    |
| 3    | Enter Name, Surname, Email, Password and Confirm password | The entered data should display in the fields                                                                                                                                                         | As Expected                                                                                                                                                                                               | Pass    |
| 4    | Click on the 'Sign up' button                             | The user is not signed up. Warning messages "Password requires digits", "Password requires uppercase" and "Password requires lowercase" are displayed below the password and confirm password fields. | The user is not signed up. Warning messages "Password requires digits", "Password requires uppercase" and "Password requires lowercase" are NOT displayed below the password and confirm password fields. | Fail    |

## TC_SIGNUP_004: Sign up with the too short password

## Test Data

Name = Test\
Surname = Test\
Email = name@service.domain\
Password = Se1\
Confirm password = Se1

## Steps

| Step | Step Details                                              | Expected Results                                                                                                                                                                         | Actual Results                                                                                                                                                                               | Results |
|------|-----------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| 1    | Navigate to home page                                     | Site should open                                                                                                                                                                         | As Expected                                                                                                                                                                                  | Pass    |
| 2    | Click on the 'Sign up' button                             | The registration page should open                                                                                                                                                        | As Expected                                                                                                                                                                                  | Pass    |
| 3    | Enter Name, Surname, Email, Password and Confirm password | The entered data should display in the fields                                                                                                                                            | As Expected                                                                                                                                                                                  | Pass    |
| 4    | Click on the 'Sign up' button                             | The user is not signed up. A warning message "The password is too short. The password should be a minimum of 6 characters." is displayed below the password and confirm password fields. | The user is not signed up. A warning message "The password is too short. The password should be a minimum of 6 characters." is NOT displayed below the password and confirm password fields. | Fail    |

## TC_SIGNUP_005: Sign up with an existing email

## Test Data

Name = Test\
Surname = Test\
Email = MehBruh11@service.domain\
Password = Secret123$\
Confirm password = Secret123$

## Steps

| Step | Step Details                                              |                                             Expected Results                                            |                                                Actual Results                                               | Results |
|------|-----------------------------------------------------------|:-------------------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                     | Site should open                                                                                        | As Expected                                                                                                 | Pass    |
| 2    | Click on the 'Sign up' button                             | The registration page should open                                                                       | As Expected                                                                                                 | Pass    |
| 3    | Enter Name, Surname, Email, Password and Confirm password | The entered data should display in the fields                                                           | As Expected                                                                                                 | Pass    |
| 4    | Click on the 'Sign up' button                             | The user is not signed up. A warning message "Email already exists" is displayed below the email field. | The user is not signed up. A warning message "Email already exists" is NOT displayed below the email field. | Fail    |

## TC_SIGNUP_006: Sign up with an invalid email

## Test Data

Name = Test\
Surname = Test\
Email = MehBruh11\
Password = Secret123$\
Confirm password = Secret123$

## Steps

| Step | Step Details                                              | Expected Results                                                                                             | Actual Results             | Results |
|------|-----------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|----------------------------|---------|
| 1    | Navigate to home page                                     | Site should open                                                                                             | As Expected                | Pass    |
| 2    | Click on the 'Sign up' button                             | The registration page should open                                                                            | As Expected                | Pass    |
| 3    | Enter Name, Surname, Email, Password and Confirm password | The entered data should display in the fields. The border color of the email field should be changed to red. | As Expected                | Pass    |
| 4    | Click on the 'Sign up' button                             | The user is not signed up.                                                                                   | The user is not signed up. | Pass    |

## TC_SIGNUP_007: Sign up with a mismatched password and a password confirmation

## Test Data

Password = Secret123$\
Confirm password = Secret123

## Steps

| Step | Step Details                                              |                                            Expected Results                                           |     Actual Results    | Results |
|------|-----------------------------------------------------------|:-----------------------------------------------------------------------------------------------------:|:---------------------:|:-------:|
| 1    | Navigate to home page                                     | Site should open                                                                                      | As Expected           | Pass    |
| 2    | Click on the 'Sign up' button                             | The registration page should open                                                                     | As Expected           | Pass    |
| 3    | Enter Name, Surname, Email, Password and Confirm password | The entered data should display in the fields                                                         | As Expected           | Pass    |
| 4    | Click on the 'Sign up' button                             | The user is not signed up. A warning message "Password & Confirm Password do not match" is displayed. | The user is signed up | Fail    |


## TC_SIGNUP_008: Sign up without Name

## Test Data

Surname = Test

## Steps

| Step | Step Details                                        |                                Expected Results                                |     Actual Results    | Results |
|------|-----------------------------------------------------|:------------------------------------------------------------------------------:|:---------------------:|:-------:|
| 1    | Navigate to home page                               |                                Site should open                                |      As Expected      |   Pass  |
| 2    | Click on the 'Sign up' button                       |                        The registration page should open                       |      As Expected      |   Pass  |
| 3    | Enter Surname, Email, Password and Confirm password |                  The entered data should display in the fields                 |      As Expected      |   Pass  |
| 4    | Click on the 'Sign up' button                       | The user is not signed up. The warning message "Enter your name" is displayed. | The user is signed up |   Fail  |


## TC_SIGNUP_009: Sign up without Surname

## Test Data

Name = Test

## Steps

| Step | Step Details                                     |                                  Expected Results                                 |     Actual Results    | Results |
|------|--------------------------------------------------|:---------------------------------------------------------------------------------:|:---------------------:|:-------:|
| 1    | Navigate to home page                            |                                  Site should open                                 |      As Expected      |   Pass  |
| 2    | Click on the 'Sign up' button                    |                         The registration page should open                         |      As Expected      |   Pass  |
| 3    | Enter Name, Email, Password and Confirm password |                   The entered data should display in the fields                   |      As Expected      |   Pass  |
| 4    | Click on the 'Sign up' button                    | The user is not signed up. The warning message "Enter your surname" is displayed. | The user is signed up |   Fail  |

## TC_SIGNUP_010: Sign up with an invalid Name with numbers

## Test Data

Name = 123\
Surname = Test

## Steps

| Step | Step Details                                              |                                                          Expected Results                                                         |     Actual Results    | Results |
|------|-----------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------:|:---------------------:|:-------:|
| 1    | Navigate to home page                                     |                                                          Site should open                                                         |      As Expected      |   Pass  |
| 2    | Click on the 'Sign up' button                             |                                                 The registration page should open                                                 |      As Expected      |   Pass  |
| 3    | Enter Name, Surname, Email, Password and Confirm password |                                           The entered data should display in the fields                                           |      As Expected      |   Pass  |
| 4    | Click on the 'Sign up' button                             | The user is not signed up. A warning message "Name must not contain non-alphabetic characters" is displayed below the name field. | The user is signed up |   Fail  |

## TC_SIGNUP_011: Sign up with an invalid Surname with numbers

## Test Data

Name = Test\
Surname = 123

## Steps

| Step | Step Details                                              |                                                             Expected Results                                                            |     Actual Results    | Results |
|------|-----------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------:|:---------------------:|:-------:|
| 1    | Navigate to home page                                     |                                                             Site should open                                                            |      As Expected      |   Pass  |
| 2    | Click on the 'Sign up' button                             |                                                    The registration page should open                                                    |      As Expected      |   Pass  |
| 3    | Enter Name, Surname, Email, Password and Confirm password |                                              The entered data should display in the fields                                              |      As Expected      |   Pass  |
| 4    | Click on the 'Sign up' button                             | The user is not signed up. A warning message "Surname must not contain non-alphabetic characters" is displayed below the surname field. | The user is signed up |   Fail  |

# Forgot Password Module

## TC_FP_001: Send recovery link to the unregistered email

## Test Data

Email = name1@service.domain

## Steps

| Step | Step Details                 |                                Expected Results                               | Actual Results | Results |
|------|------------------------------|:-----------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page        | Site should open                                                              | As Expected    | Pass    |
| 2    | Click on the 'Log in' button | The login page should open                                                    | As Expected    | Pass    |
| 3    | Click 'Forgot password?'     | The Forgot Password page should open                                          | As Expected    | Pass    |
| 4    | Enter Email                  | The entered data should display in the field                                  | As Expected    | Pass    |
| 5    | Click on the 'Send' button   | The message is not sent to email. A warning message "Invalid email" is shown. | As Expected    | Pass    |


## TC_FP_002: Send recovery link to the registered email

## Test Data

Email = MehBruh11@service.domain

## Steps

| Step | Step Details                 |               Expected Results               |                                          Actual Results                                          | Results |
|------|------------------------------|:--------------------------------------------:|:------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page        | Site should open                             | As Expected                                                                                      | Pass    |
| 2    | Click on the 'Log in' button | The login page should open                   | As Expected                                                                                      | Pass    |
| 3    | Click 'Forgot password?'     | The Forgot Password page should open         | As Expected                                                                                      | Pass    |
| 4    | Enter Email                  | The entered data should display in the field | As Expected                                                                                      | Pass    |
| 5    | Click on the 'Send' button   | The message is sent to email.                | The message is not sent to email. A warning message "The server encountered an error!" is shown. | Fail    |

## TC_FP_003: Recover a password to an invalid password with only strings

## Test Data

Email =  MehBruh11@service.domain\
Recover Password = Secret\
Recover Confirm password = Secret

## Steps

| Step | Step Details                                            |                                                           Expected Results                                                          |                                          Actual Results                                          | Results |
|------|---------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                   |                                                           Site should open                                                          |                                            As Expected                                           |   Pass  |
| 2    | Click on the 'Log in' button                            |                                                      The login page should open                                                     |                                            As Expected                                           |   Pass  |
| 3    | Click 'Forgot password?'                                |                                                 The Forgot Password page should open                                                |                                            As Expected                                           |   Pass  |
| 4    | Enter Email                                             |                                             The entered data should display in the field                                            |                                            As Expected                                           |   Pass  |
| 5    | Click on the 'Send' button                              |                                                    The message is sent to email.                                                    | The message is not sent to email. A warning message "The server encountered an error!" is shown. |   Fail  |
| 6    | Click on the reset password link that sent to the email |                                                The Recovery Password page should open                                               |                                                                                                  | Skipped |
| 7    | Enter Email, Recover Password, Confirm Recover Password |                                             The entered data should display in the field                                            |                                                                                                  | Skipped |
| 8    | Click on the 'Reset password' button                    | The password is not reset. A warning message "Password requires digit" is displayed below the password and confirm password fields. |                                                                                                  | Skipped |

## TC_FP_004: Recover a password to an invalid password with only numbers

## Test Data

Email =  MehBruh11@service.domain\
Recover Password = 123456\
Recover Confirm password = 123456

## Steps

| Step | Step Details                                            |                                                                              Expected Results                                                                             |                                          Actual Results                                          | Results |
|------|---------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                   |                                                                              Site should open                                                                             |                                            As Expected                                           |   Pass  |
| 2    | Click on the 'Log in' button                            |                                                                         The login page should open                                                                        |                                            As Expected                                           |   Pass  |
| 3    | Click 'Forgot password?'                                |                                                                    The Forgot Password page should open                                                                   |                                            As Expected                                           |   Pass  |
| 4    | Enter Email                                             |                                                                The entered data should display in the field                                                               |                                            As Expected                                           |   Pass  |
| 5    | Click on the 'Send' button                              |                                                                       The message is sent to email.                                                                       | The message is not sent to email. A warning message "The server encountered an error!" is shown. |   Fail  |
| 6    | Click on the reset password link that sent to the email |                                                                   The Recovery Password page should open                                                                  |                                                                                                  | Skipped |
| 7    | Enter Email, Recover Password, Confirm Recover Password |                                                                The entered data should display in the field                                                               |                                                                                                  | Skipped |
| 8    | Click on the 'Reset password' button                    | The password is not reset. Warning messages "Password requires uppercase" and "Password requires lowercase" are displayed below the password and confirm password fields. |                                                                                                  | Skipped |

## TC_FP_005: Recover a password to an invalid password with only special characters

## Test Data

Email =  MehBruh11@service.domain\
Recover Password = @@@@@@\
Recover Confirm password = @@@@@@

## Steps

| Step | Step Details                                            |                                                                                            Expected Results                                                                                           |                                          Actual Results                                          | Results |
|------|---------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                   |                                                                                            Site should open                                                                                           |                                            As Expected                                           |   Pass  |
| 2    | Click on the 'Log in' button                            |                                                                                       The login page should open                                                                                      |                                            As Expected                                           |   Pass  |
| 3    | Click 'Forgot password?'                                |                                                                                  The Forgot Password page should open                                                                                 |                                            As Expected                                           |   Pass  |
| 4    | Enter Email                                             |                                                                              The entered data should display in the field                                                                             |                                            As Expected                                           |   Pass  |
| 5    | Click on the 'Send' button                              |                                                                                     The message is sent to email.                                                                                     | The message is not sent to email. A warning message "The server encountered an error!" is shown. |   Fail  |
| 6    | Click on the reset password link that sent to the email |                                                                                 The Recovery Password page should open                                                                                |                                                                                                  | Skipped |
| 7    | Enter Email, Recover Password, Confirm Recover Password |                                                                              The entered data should display in the field                                                                             |                                                                                                  | Skipped |
| 8    | Click on the 'Reset password' button                    | The password is not reset. Warning messages "Password requires digits", "Password requires uppercase" and "Password requires lowercase" are displayed below the password and confirm password fields. |                                                                                                  | Skipped |


## TC_FP_005: Recover a password to a password less than 6 characters.

## Test Data

Email =  MehBruh11@service.domain\
Recover Password = Se1\
Recover Confirm password = Se1

## Steps

| Step | Step Details                                            |                                                                                     Expected Results                                                                                     |                                          Actual Results                                          | Results |
|------|---------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                   |                                                                                     Site should open                                                                                     |                                            As Expected                                           |   Pass  |
| 2    | Click on the 'Log in' button                            |                                                                                The login page should open                                                                                |                                            As Expected                                           |   Pass  |
| 3    | Click 'Forgot password?'                                |                                                                           The Forgot Password page should open                                                                           |                                            As Expected                                           |   Pass  |
| 4    | Enter Email                                             |                                                                       The entered data should display in the field                                                                       |                                            As Expected                                           |   Pass  |
| 5    | Click on the 'Send' button                              |                                                                               The message is sent to email.                                                                              | The message is not sent to email. A warning message "The server encountered an error!" is shown. |   Fail  |
| 6    | Click on the reset password link that sent to the email |                                                                          The Recovery Password page should open                                                                          |                                                                                                  | Skipped |
| 7    | Enter Email, Recover Password, Confirm Recover Password |                                                                       The entered data should display in the field                                                                       |                                                                                                  | Skipped |
| 8    | Click on the 'Reset password' button                    | The password is not reset. A warning message "The password is too short. The password should be a minimum of 6 characters." is displayed below the password and confirm password fields. |                                                                                                  | Skipped |


## TC_FP_006: Recover a password with mismatched passwords

## Test Data

Email =  MehBruh11@service.domain\
Recover Password = Secret123$\
Recover Confirm password = Secret123

## Steps

| Step | Step Details                                            |                                            Expected Results                                           |                                          Actual Results                                          | Results |
|------|---------------------------------------------------------|:-----------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                   |                                            Site should open                                           |                                            As Expected                                           |   Pass  |
| 2    | Click on the 'Log in' button                            |                                       The login page should open                                      |                                            As Expected                                           |   Pass  |
| 3    | Click 'Forgot password?'                                |                                  The Forgot Password page should open                                 |                                            As Expected                                           |   Pass  |
| 4    | Enter Email                                             |                              The entered data should display in the field                             |                                            As Expected                                           |   Pass  |
| 5    | Click on the 'Send' button                              |                                     The message is sent to email.                                     | The message is not sent to email. A warning message "The server encountered an error!" is shown. |   Fail  |
| 6    | Click on the reset password link that sent to the email |                                 The Recovery Password page should open                                |                                                                                                  | Skipped |
| 7    | Enter Email, Recover Password, Confirm Recover Password |                              The entered data should display in the field                             |                                                                                                  | Skipped |
| 8    | Click on the 'Reset password' button                    | The password is not reset. A warning message "Password & Confirm Password do not match" is displayed. |                                                                                                  | Skipped |


## TC_FP_007: Recover a password to the old password

## Test Data

Email =  MehBruh11@service.domain\
Recover Password = Secret123$\
Recover Confirm password = Secret123$

## Steps

| Step | Step Details                                            |                                                      Expected Results                                                      |                                          Actual Results                                          | Results |
|------|---------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                   |                                                      Site should open                                                      |                                            As Expected                                           |   Pass  |
| 2    | Click on the 'Log in' button                            |                                                 The login page should open                                                 |                                            As Expected                                           |   Pass  |
| 3    | Click 'Forgot password?'                                |                                            The Forgot Password page should open                                            |                                            As Expected                                           |   Pass  |
| 4    | Enter Email                                             |                                        The entered data should display in the field                                        |                                            As Expected                                           |   Pass  |
| 5    | Click on the 'Send' button                              |                                                The message is sent to email.                                               | The message is not sent to email. A warning message "The server encountered an error!" is shown. |   Fail  |
| 6    | Click on the reset password link that sent to the email |                                           The Recovery Password page should open                                           |                                                                                                  | Skipped |
| 7    | Enter Email, Recover Password, Confirm Recover Password |                                        The entered data should display in the field                                        |                                                                                                  | Skipped |
| 8    | Click on the 'Reset password' button                    | The password is not reset. A warning message "The new password cannot be the same as your current password!" is displayed. |                                                                                                  | Skipped |


## TC_FP_008: Recover a password with the blank password

## Test Data

Email =  MehBruh11@service.domain\
Recover Password = ''\
Recover Confirm password = ''

## Steps

| Step | Step Details                                            |                                                         Expected Results                                                         |                                          Actual Results                                          | Results |
|------|---------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                   |                                                         Site should open                                                         |                                            As Expected                                           |   Pass  |
| 2    | Click on the 'Log in' button                            |                                                    The login page should open                                                    |                                            As Expected                                           |   Pass  |
| 3    | Click 'Forgot password?'                                |                                               The Forgot Password page should open                                               |                                            As Expected                                           |   Pass  |
| 4    | Enter Email                                             |                                           The entered data should display in the field                                           |                                            As Expected                                           |   Pass  |
| 5    | Click on the 'Send' button                              |                                                   The message is sent to email.                                                  | The message is not sent to email. A warning message "The server encountered an error!" is shown. |   Fail  |
| 6    | Click on the reset password link that sent to the email |                                              The Recovery Password page should open                                              |                                                                                                  | Skipped |
| 7    | Enter Email, Recover Password, Confirm Recover Password |                                           The entered data should display in the field                                           |                                                                                                  | Skipped |
| 8    | Click on the 'Reset password' button                    | The password is not reset. A warning message "Password is required" is displayed below the password and confirm password fields. |                                                                                                  | Skipped |


# Edit Profile Module

## TC_PROFILE_001: Edit profile with the valide date of birth

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Date = 3/3/2000

## Steps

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

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Date = 3/3/2024

## Steps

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


## TC_PROFILE_003: Edit profile with the incorrect date of birth with only strings

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Date = Secret

## Steps

| Step | Step Details                       |                                       Expected Results                                      | Actual Results | Results |
|------|------------------------------------|:-------------------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page              |                                       Site should open                                      |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button       |                                  The login page should open                                 |   As Expected  |   Pass  |
| 3    | Enter Email and Password           |                        The entered data should display in the fields                        |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button       |                      The user is logged in. The home page should open.                      |   As Expected  |   Pass  |
| 5    | Click on the account button        |                                 The account page should open                                |   As Expected  |   Pass  |
| 6    | Click on the 'Edit Profile' button |                            Date and Location fields are editable                            |   As Expected  |   Pass  |
| 7    | Enter Date                         |                         The entered data should display in the field                        |   As Expected  |   Pass  |
| 8    | Click on the 'Save' button         | The date field is not updated. The border color of the date field should be changed to red. |   As Expected  |   Pass  |


## TC_PROFILE_004: Edit profile with the incorrect date of birth with only special characters

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Date = @@@

## Steps

| Step | Step Details                       |                                       Expected Results                                      | Actual Results | Results |
|------|------------------------------------|:-------------------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page              |                                       Site should open                                      |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button       |                                  The login page should open                                 |   As Expected  |   Pass  |
| 3    | Enter Email and Password           |                        The entered data should display in the fields                        |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button       |                      The user is logged in. The home page should open.                      |   As Expected  |   Pass  |
| 5    | Click on the account button        |                                 The account page should open                                |   As Expected  |   Pass  |
| 6    | Click on the 'Edit Profile' button |                            Date and Location fields are editable                            |   As Expected  |   Pass  |
| 7    | Enter Date                         |                         The entered data should display in the field                        |   As Expected  |   Pass  |
| 8    | Click on the 'Save' button         | The date field is not updated. The border color of the date field should be changed to red. |   As Expected  |   Pass  |

## TC_PROFILE_005: Edit profile with the incorrect date of birth with only numbers

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Date = 332023

## Steps

| Step | Step Details                       |                                       Expected Results                                      | Actual Results | Results |
|------|------------------------------------|:-------------------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page              |                                       Site should open                                      |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button       |                                  The login page should open                                 |   As Expected  |   Pass  |
| 3    | Enter Email and Password           |                        The entered data should display in the fields                        |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button       |                      The user is logged in. The home page should open.                      |   As Expected  |   Pass  |
| 5    | Click on the account button        |                                 The account page should open                                |   As Expected  |   Pass  |
| 6    | Click on the 'Edit Profile' button |                            Date and Location fields are editable                            |   As Expected  |   Pass  |
| 7    | Enter Date                         |                         The entered data should display in the field                        |   As Expected  |   Pass  |
| 8    | Click on the 'Save' button         | The date field is not updated. The border color of the date field should be changed to red. |   As Expected  |   Pass  |

# TC_PROFILE_006: Edit profile with the incorrect date of birth greater than 31

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Date = 3/32/2023

## Steps

| Step | Step Details                       |                                       Expected Results                                      | Actual Results | Results |
|------|------------------------------------|:-------------------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page              |                                       Site should open                                      |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button       |                                  The login page should open                                 |   As Expected  |   Pass  |
| 3    | Enter Email and Password           |                        The entered data should display in the fields                        |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button       |                      The user is logged in. The home page should open.                      |   As Expected  |   Pass  |
| 5    | Click on the account button        |                                 The account page should open                                |   As Expected  |   Pass  |
| 6    | Click on the 'Edit Profile' button |                            Date and Location fields are editable                            |   As Expected  |   Pass  |
| 7    | Enter Date                         |                         The entered data should display in the field                        |   As Expected  |   Pass  |
| 8    | Click on the 'Save' button         | The date field is not updated. The border color of the date field should be changed to red. |   As Expected  |   Pass  |

# TC_PROFILE_007: Edit profile with the incorrect date of birth, where month greater than 12

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Date = 13/3/2023

## Steps

| Step | Step Details                       |                                       Expected Results                                      | Actual Results | Results |
|------|------------------------------------|:-------------------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page              |                                       Site should open                                      |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button       |                                  The login page should open                                 |   As Expected  |   Pass  |
| 3    | Enter Email and Password           |                        The entered data should display in the fields                        |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button       |                      The user is logged in. The home page should open.                      |   As Expected  |   Pass  |
| 5    | Click on the account button        |                                 The account page should open                                |   As Expected  |   Pass  |
| 6    | Click on the 'Edit Profile' button |                            Date and Location fields are editable                            |   As Expected  |   Pass  |
| 7    | Enter Date                         |                         The entered data should display in the field                        |   As Expected  |   Pass  |
| 8    | Click on the 'Save' button         | The date field is not updated. The border color of the date field should be changed to red. |   As Expected  |   Pass  |

# TC_PROFILE_008: Edit profile with the incorrect date of birth, where month equals 0

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Date = 0/3/2023

## Steps

| Step | Step Details                       |                                       Expected Results                                      | Actual Results | Results |
|------|------------------------------------|:-------------------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page              |                                       Site should open                                      |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button       |                                  The login page should open                                 |   As Expected  |   Pass  |
| 3    | Enter Email and Password           |                        The entered data should display in the fields                        |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button       |                      The user is logged in. The home page should open.                      |   As Expected  |   Pass  |
| 5    | Click on the account button        |                                 The account page should open                                |   As Expected  |   Pass  |
| 6    | Click on the 'Edit Profile' button |                            Date and Location fields are editable                            |   As Expected  |   Pass  |
| 7    | Enter Date                         |                         The entered data should display in the field                        |   As Expected  |   Pass  |
| 8    | Click on the 'Save' button         | The date field is not updated. The border color of the date field should be changed to red. |   As Expected  |   Pass  |

# TC_PROFILE_009: Edit profile with the incorrect date of birth, where date equals 0

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Date = 3/0/2023

## Steps

| Step | Step Details                       |                                       Expected Results                                      | Actual Results | Results |
|------|------------------------------------|:-------------------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page              |                                       Site should open                                      |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button       |                                  The login page should open                                 |   As Expected  |   Pass  |
| 3    | Enter Email and Password           |                        The entered data should display in the fields                        |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button       |                      The user is logged in. The home page should open.                      |   As Expected  |   Pass  |
| 5    | Click on the account button        |                                 The account page should open                                |   As Expected  |   Pass  |
| 6    | Click on the 'Edit Profile' button |                            Date and Location fields are editable                            |   As Expected  |   Pass  |
| 7    | Enter Date                         |                         The entered data should display in the field                        |   As Expected  |   Pass  |
| 8    | Click on the 'Save' button         | The date field is not updated. The border color of the date field should be changed to red. |   As Expected  |   Pass  |

## TC_PROFILE_010: Edit date of birth without backslash

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Date = 3 3 2023

## Steps

| Step | Step Details                       |                  Expected Results                 | Actual Results | Results |
|------|------------------------------------|:-------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page              |                  Site should open                 |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button       |             The login page should open            |   As Expected  |   Pass  |
| 3    | Enter Email and Password           |   The entered data should display in the fields   |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button       | The user is logged in. The home page should open. |   As Expected  |   Pass  |
| 5    | Click on the account button        |            The account page should open           |   As Expected  |   Pass  |
| 6    | Click on the 'Edit Profile' button |       Date and Location fields are editable       |   As Expected  |   Pass  |
| 7    | Enter Date                         |    The entered data should display in the field   |   As Expected  |   Pass  |
| 8    | Click on the 'Save' button         |             The date field is updated.            |   As Expected  |   Pass  |


## TC_PROFILE_011: Edit profile with the correct location

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Location = Lviv

## Steps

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


## TC_PROFILE_012: Edit profile with the incorrect location with only numbers

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Location = 1234

## Steps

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


## TC_PROFILE_013: Edit profile with the incorrect location with only special characters

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Location = @@@@

## Steps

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


## TC_PROFILE_014: Edit profile with too short location

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Location = Lv

## Steps

| Step | Step Details                       |                                       Expected Results                                       |         Actual Results         | Results |
|------|------------------------------------|:--------------------------------------------------------------------------------------------:|:------------------------------:|:-------:|
| 1    | Navigate to home page              |                                       Site should open                                       |           As Expected          |   Pass  |
| 2    | Click on the 'Log in' button       |                                  The login page should open                                  |           As Expected          |   Pass  |
| 3    | Enter Email and Password           |                         The entered data should display in the fields                        |           As Expected          |   Pass  |
| 4    | Click on the 'Log in' button       |                       The user is logged in. The home page should open.                      |           As Expected          |   Pass  |
| 5    | Click on the account button        |                                 The account page should open                                 |           As Expected          |   Pass  |
| 6    | Click on the 'Edit Profile' button |                             Date and Location fields are editable                            |           As Expected          |   Pass  |
| 7    | Enter Location                     |                         The entered data should display in the field                         |           As Expected          |   Pass  |
| 8    | Click on the 'Save' button         | The location field is not updated. A warning message "Enter at least 3 characters" is shown. | The location field is updated. |   Fail  |

## TC_PROFILE_015: Remove date of birth

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Date = ''

## Steps

| Step | Step Details                       |                  Expected Results                 |      Actual Results      | Results |
|------|------------------------------------|:-------------------------------------------------:|:------------------------:|:-------:|
| 1    | Navigate to home page              |                  Site should open                 |        As Expected       |   Pass  |
| 2    | Click on the 'Log in' button       |             The login page should open            |        As Expected       |   Pass  |
| 3    | Enter Email and Password           |   The entered data should display in the fields   |        As Expected       |   Pass  |
| 4    | Click on the 'Log in' button       | The user is logged in. The home page should open. |        As Expected       |   Pass  |
| 5    | Click on the account button        |            The account page should open           |        As Expected       |   Pass  |
| 6    | Click on the 'Edit Profile' button |       Date and Location fields are editable       |        As Expected       |   Pass  |
| 7    | Enter Date                         |    The entered data should display in the field   |        As Expected       |   Pass  |
| 8    | Click on the 'Save' button         |                The date is updated.               | The date is not updated. |   Fail  |


# TC_PROFILE_016: Remove location

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Location = ''

## Steps

| Step | Step Details                       |                  Expected Results                 |      Actual Results      | Results |
|------|------------------------------------|:-------------------------------------------------:|:------------------------:|:-------:|
| 1    | Navigate to home page              |                  Site should open                 |        As Expected       |   Pass  |
| 2    | Click on the 'Log in' button       |             The login page should open            |        As Expected       |   Pass  |
| 3    | Enter Email and Password           |   The entered data should display in the fields   |        As Expected       |   Pass  |
| 4    | Click on the 'Log in' button       | The user is logged in. The home page should open. |        As Expected       |   Pass  |
| 5    | Click on the account button        |            The account page should open           |        As Expected       |   Pass  |
| 6    | Click on the 'Edit Profile' button |       Date and Location fields are editable       |        As Expected       |   Pass  |
| 7    | Enter Location                     |    The entered data should display in the field   |        As Expected       |   Pass  |
| 8    | Click on the 'Save' button         |                The date is updated.               | The date is not updated. |   Fail  |

## TC_PROFILE_017: Reset the password with valid values

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Reset Password = Secret123\
Reset Confirm password = Secret123

## Steps

| Step | Step Details                                           |                  Expected Results                  |                                          Actual Results                                          | Results |
|------|--------------------------------------------------------|:--------------------------------------------------:|:------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                  |                  Site should open                  |                                            As Expected                                           |   Pass  |
| 2    | Click on the 'Log in' button                           |             The login page should open             |                                            As Expected                                           |   Pass  |
| 3    | Enter Email and Password                               |    The entered data should display in the fields   |                                            As Expected                                           |   Pass  |
| 4    | Click on the 'Log in' button                           |  The user is logged in. The home page should open. |                                            As Expected                                           |   Pass  |
| 5    | Click on the account button                            |            The account page should open            |                                            As Expected                                           |   Pass  |
| 6    | Click on the 'Reset Password' button                   | A password reset confirmation pop-up should appear |                                            As Expected                                           |   Pass  |
| 7    | Click on the 'Yes' button                              | The reset password  page should open               | A warning message "The server encountered an error!" is shown under the 'Reset Password' button. |   Fail  |
| 8    | Enter Password, Reset Password, Reset Confirm password |    The entered data should display in the field    |                                                                                                  | Skipped |
| 9    | Click on the 'Reset Password' button                   | The password is reset.                             |                                                                                                  | Skipped |

## TC_PROFILE_018: Reset the password with mismatched passwords

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Reset Password = Secret123\
Reset Confirm password = Secret12

## Steps

| Step | Step Details                                           |                                            Expected Results                                           |                                          Actual Results                                          | Results |
|------|--------------------------------------------------------|:-----------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                  |                                            Site should open                                           |                                            As Expected                                           |   Pass  |
| 2    | Click on the 'Log in' button                           |                                       The login page should open                                      |                                            As Expected                                           |   Pass  |
| 3    | Enter Email and Password                               |                             The entered data should display in the fields                             |                                            As Expected                                           |   Pass  |
| 4    | Click on the 'Log in' button                           |                           The user is logged in. The home page should open.                           |                                            As Expected                                           |   Pass  |
| 5    | Click on the account button                            |                                      The account page should open                                     |                                            As Expected                                           |   Pass  |
| 6    | Click on the 'Reset Password' button                   | A password reset confirmation pop-up should appear                                                    |                                            As Expected                                           |   Pass  |
| 7    | Click on the 'Yes' button                              | The reset password  page should open                                                                  | A warning message "The server encountered an error!" is shown under the 'Reset Password' button. |   Fail  |
| 8    | Enter Password, Reset Password, Reset Confirm password |                              The entered data should display in the field                             |                                                                                                  | Skipped |
| 9    | Click on the 'Reset Password' button                   | The password is not reset. A warning message "Password & Confirm Password do not match" is displayed. |                                                                                                  | Skipped |

## TC_PROFILE_019: Reset the password to the old password

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Reset Password = Secret123$\
Reset Confirm password = Secret123$

## Steps

| Step | Step Details                                           |                                                      Expected Results                                                      |                                          Actual Results                                          | Results |
|------|--------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                  |                                                      Site should open                                                      |                                            As Expected                                           |   Pass  |
| 2    | Click on the 'Log in' button                           |                                                 The login page should open                                                 |                                            As Expected                                           |   Pass  |
| 3    | Enter Email and Password                               |                                        The entered data should display in the fields                                       |                                            As Expected                                           |   Pass  |
| 4    | Click on the 'Log in' button                           |                                      The user is logged in. The home page should open.                                     |                                            As Expected                                           |   Pass  |
| 5    | Click on the account button                            |                                                The account page should open                                                |                                            As Expected                                           |   Pass  |
| 6    | Click on the 'Reset Password' button                   | A password reset confirmation pop-up should appear                                                                         |                                            As Expected                                           |   Pass  |
| 7    | Click on the 'Yes' button                              | The reset password  page should open                                                                                       | A warning message "The server encountered an error!" is shown under the 'Reset Password' button. |   Fail  |
| 8    | Enter Password, Reset Password, Reset Confirm password |                                        The entered data should display in the field                                        |                                                                                                  | Skipped |
| 9    | Click on the 'Reset Password' button                   | The password is not reset. A warning message "The new password cannot be the same as your current password!" is displayed. |                                                                                                  | Skipped |

## TC_PROFILE_020: Reset the password to an invalid password with only numbers

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Reset Password = 123456\
Reset Confirm password = 123456

## Steps

| Step | Step Details                                           |                                                                              Expected Results                                                                             |                                          Actual Results                                          | Results |
|------|--------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                  |                                                                              Site should open                                                                             |                                            As Expected                                           |   Pass  |
| 2    | Click on the 'Log in' button                           |                                                                         The login page should open                                                                        |                                            As Expected                                           |   Pass  |
| 3    | Enter Email and Password                               |                                                               The entered data should display in the fields                                                               |                                            As Expected                                           |   Pass  |
| 4    | Click on the 'Log in' button                           |                                                             The user is logged in. The home page should open.                                                             |                                            As Expected                                           |   Pass  |
| 5    | Click on the account button                            |                                                                        The account page should open                                                                       |                                            As Expected                                           |   Pass  |
| 6    | Click on the 'Reset Password' button                   | A password reset confirmation pop-up should appear                                                                                                                        |                                            As Expected                                           |   Pass  |
| 7    | Click on the 'Yes' button                              | The reset password  page should open                                                                                                                                      | A warning message "The server encountered an error!" is shown under the 'Reset Password' button. |   Fail  |
| 8    | Enter Password, Reset Password, Reset Confirm password |                                                                The entered data should display in the field                                                               |                                                                                                  | Skipped |
| 9    | Click on the 'Reset Password' button                   | The password is not reset. Warning messages "Password requires uppercase" and "Password requires lowercase" are displayed below the password and confirm password fields. |                                                                                                  | Skipped |

## TC_PROFILE_021: Reset the password to an invalid password with only strings

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Reset Password = Secret\
Reset Confirm password = Secret

## Steps

| Step | Step Details                                           |                                                           Expected Results                                                          |                                          Actual Results                                          | Results |
|------|--------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                  |                                                           Site should open                                                          |                                            As Expected                                           |   Pass  |
| 2    | Click on the 'Log in' button                           |                                                      The login page should open                                                     |                                            As Expected                                           |   Pass  |
| 3    | Enter Email and Password                               |                                            The entered data should display in the fields                                            |                                            As Expected                                           |   Pass  |
| 4    | Click on the 'Log in' button                           |                                          The user is logged in. The home page should open.                                          |                                            As Expected                                           |   Pass  |
| 5    | Click on the account button                            |                                                     The account page should open                                                    |                                            As Expected                                           |   Pass  |
| 6    | Click on the 'Reset Password' button                   | A password reset confirmation pop-up should appear                                                                                  |                                            As Expected                                           |   Pass  |
| 7    | Click on the 'Yes' button                              | The reset password  page should open                                                                                                | A warning message "The server encountered an error!" is shown under the 'Reset Password' button. |   Fail  |
| 8    | Enter Password, Reset Password, Reset Confirm password |                                             The entered data should display in the field                                            |                                                                                                  | Skipped |
| 9    | Click on the 'Reset Password' button                   | The password is not reset. A warning message "Password requires digit" is displayed below the password and confirm password fields. |                                                                                                  | Skipped |

## TC_PROFILE_022: Reset the password to an invalid password with only special characters

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Reset Password = @@@@@@\
Reset Confirm password = @@@@@@

## Steps

| Step | Step Details                                           |                                                                                            Expected Results                                                                                           |                                          Actual Results                                          | Results |
|------|--------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                  |                                                                                            Site should open                                                                                           |                                            As Expected                                           |   Pass  |
| 2    | Click on the 'Log in' button                           |                                                                                       The login page should open                                                                                      |                                            As Expected                                           |   Pass  |
| 3    | Enter Email and Password                               |                                                                             The entered data should display in the fields                                                                             |                                            As Expected                                           |   Pass  |
| 4    | Click on the 'Log in' button                           |                                                                           The user is logged in. The home page should open.                                                                           |                                            As Expected                                           |   Pass  |
| 5    | Click on the account button                            |                                                                                      The account page should open                                                                                     |                                            As Expected                                           |   Pass  |
| 6    | Click on the 'Reset Password' button                   | A password reset confirmation pop-up should appear                                                                                                                                                    |                                            As Expected                                           |   Pass  |
| 7    | Click on the 'Yes' button                              | The reset password  page should open                                                                                                                                                                  | A warning message "The server encountered an error!" is shown under the 'Reset Password' button. |   Fail  |
| 8    | Enter Password, Reset Password, Reset Confirm password |                                                                              The entered data should display in the field                                                                             |                                                                                                  | Skipped |
| 9    | Click on the 'Reset Password' button                   | The password is not reset. Warning messages "Password requires digits", "Password requires uppercase" and "Password requires lowercase" are displayed below the password and confirm password fields. |                                                                                                  | Skipped |


## TC_PROFILE_023: Reset the password to a password less than 6 characters.

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Reset Password = Se1\
Reset Confirm password = Se1

## Steps

| Step | Step Details                                           |                                                                                     Expected Results                                                                                     |                                          Actual Results                                          | Results |
|------|--------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                  |                                                                                     Site should open                                                                                     |                                            As Expected                                           |   Pass  |
| 2    | Click on the 'Log in' button                           |                                                                                The login page should open                                                                                |                                            As Expected                                           |   Pass  |
| 3    | Enter Email and Password                               |                                                                       The entered data should display in the fields                                                                      |                                            As Expected                                           |   Pass  |
| 4    | Click on the 'Log in' button                           |                                                                     The user is logged in. The home page should open.                                                                    |                                            As Expected                                           |   Pass  |
| 5    | Click on the account button                            |                                                                               The account page should open                                                                               |                                            As Expected                                           |   Pass  |
| 6    | Click on the 'Reset Password' button                   | A password reset confirmation pop-up should appear                                                                                                                                       |                                            As Expected                                           |   Pass  |
| 7    | Click on the 'Yes' button                              | The reset password  page should open                                                                                                                                                     | A warning message "The server encountered an error!" is shown under the 'Reset Password' button. |   Fail  |
| 8    | Enter Password, Reset Password, Reset Confirm password |                                                                       The entered data should display in the field                                                                       |                                                                                                  | Skipped |
| 9    | Click on the 'Reset Password' button                   | The password is not reset. A warning message "The password is too short. The password should be a minimum of 6 characters." is displayed below the password and confirm password fields. |                                                                                                  | Skipped |

## TC_PROFILE_024: Reset the password to a blank password.

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Reset Password = ''\
Reset Confirm password = ''

## Steps

| Step | Step Details                                           |                                                         Expected Results                                                         |                                          Actual Results                                          | Results |
|------|--------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------:|:-------:|
| 1    | Navigate to home page                                  |                                                         Site should open                                                         |                                            As Expected                                           |   Pass  |
| 2    | Click on the 'Log in' button                           |                                                    The login page should open                                                    |                                            As Expected                                           |   Pass  |
| 3    | Enter Email and Password                               |                                           The entered data should display in the fields                                          |                                            As Expected                                           |   Pass  |
| 4    | Click on the 'Log in' button                           |                                         The user is logged in. The home page should open.                                        |                                            As Expected                                           |   Pass  |
| 5    | Click on the account button                            |                                                   The account page should open                                                   |                                            As Expected                                           |   Pass  |
| 6    | Click on the 'Reset Password' button                   |                                        A password reset confirmation pop-up should appear                                        |                                            As Expected                                           |   Pass  |
| 7    | Click on the 'Yes' button                              |                                               The reset password  page should open                                               | A warning message "The server encountered an error!" is shown under the 'Reset Password' button. |   Fail  |
| 8    | Enter Password, Reset Password, Reset Confirm password |                                           The entered data should display in the field                                           |                                                                                                  | Skipped |
| 9    | Click on the 'Reset Password' button                   | The password is not reset. A warning message "Password is required" is displayed below the password and confirm password fields. |                                                                                                  | Skipped |

## TC_PROFILE_025: Add JPG image as Avatar

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Image = Cat.jpg

## Steps

| Step | Step Details                     |                  Expected Results                 | Actual Results | Results |
|------|----------------------------------|:-------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page            |                  Site should open                 |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button     |             The login page should open            |   As Expected  |   Pass  |
| 3    | Enter Email and Password         |   The entered data should display in the fields   |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button     | The user is logged in. The home page should open. |   As Expected  |   Pass  |
| 5    | Click on the account button      |            The account page should open           |   As Expected  |   Pass  |
| 6    | Click on the Avatar              | File Explorer should open                         |   As Expected  |   Pass  |
| 7    | Choose Image                     | Avatar should change to the appropriate image     |   As Expected  |   Pass  |
| 8    | Click on the 'Save Image' button | Image should save                                 |   As Expected  |   Pass  |

## TC_PROFILE_026: Add PNG image as Avatar

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Image = Cat.png

## Steps

| Step | Step Details                     |                  Expected Results                 | Actual Results | Results |
|------|----------------------------------|:-------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page            |                  Site should open                 |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button     |             The login page should open            |   As Expected  |   Pass  |
| 3    | Enter Email and Password         |   The entered data should display in the fields   |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button     | The user is logged in. The home page should open. |   As Expected  |   Pass  |
| 5    | Click on the account button      |            The account page should open           |   As Expected  |   Pass  |
| 6    | Click on the Avatar              | File Explorer should open                         |   As Expected  |   Pass  |
| 7    | Choose Image                     | Avatar should change to the appropriate image     |   As Expected  |   Pass  |
| 8    | Click on the 'Save Image' button | Image should save                                 |   As Expected  |   Pass  |

## TC_PROFILE_027: Add SVG image as Avatar

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Image = Cat.svg

## Steps

| Step | Step Details                     |                  Expected Results                 | Actual Results | Results |
|------|----------------------------------|:-------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page            |                  Site should open                 |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button     |             The login page should open            |   As Expected  |   Pass  |
| 3    | Enter Email and Password         |   The entered data should display in the fields   |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button     | The user is logged in. The home page should open. |   As Expected  |   Pass  |
| 5    | Click on the account button      |            The account page should open           |   As Expected  |   Pass  |
| 6    | Click on the Avatar              | File Explorer should open                         |   As Expected  |   Pass  |
| 7    | Choose Image                     | Avatar should change to the appropriate image     |   As Expected  |   Pass  |
| 8    | Click on the 'Save Image' button | Image should save                                 |   As Expected  |   Pass  |

## TC_PROFILE_028: Add GIF image as Avatar

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Image = Cat.gif

## Steps

| Step | Step Details                     |                  Expected Results                 | Actual Results | Results |
|------|----------------------------------|:-------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page            |                  Site should open                 |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button     |             The login page should open            |   As Expected  |   Pass  |
| 3    | Enter Email and Password         |   The entered data should display in the fields   |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button     | The user is logged in. The home page should open. |   As Expected  |   Pass  |
| 5    | Click on the account button      |            The account page should open           |   As Expected  |   Pass  |
| 6    | Click on the Avatar              | File Explorer should open                         |   As Expected  |   Pass  |
| 7    | Choose Image                     | Avatar should change to the appropriate image     |   As Expected  |   Pass  |
| 8    | Click on the 'Save Image' button | Image should save                                 |   As Expected  |   Pass  |


## TC_PROFILE_029: Add image with an incorrect format

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Image = Cat.pdf

## Steps

| Step | Step Details                     |                  Expected Results                 | Actual Results | Results |
|------|----------------------------------|:-------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page            |                  Site should open                 |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button     |             The login page should open            |   As Expected  |   Pass  |
| 3    | Enter Email and Password         |   The entered data should display in the fields   |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button     | The user is logged in. The home page should open. |   As Expected  |   Pass  |
| 5    | Click on the account button      |            The account page should open           |   As Expected  |   Pass  |
| 6    | Click on the Avatar              | File Explorer should open                         |   As Expected  |   Pass  |
| 7    | Choose Image                     | Avatar should change to broken image              |   As Expected  |   Pass  |
| 8    | Click on the 'Save Image' button | Image should not save                             |   Image saved  |   Fail  |

## TC_PROFILE_030: Delete Avatar

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$\
Image = Cat.jpg

## Steps

| Step | Step Details                     |                       Expected Results                      | Actual Results | Results |
|------|----------------------------------|:-----------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page            |                       Site should open                      |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button     |                  The login page should open                 |   As Expected  |   Pass  |
| 3    | Enter Email and Password         |        The entered data should display in the fields        |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button     |      The user is logged in. The home page should open.      |   As Expected  |   Pass  |
| 5    | Click on the account button      |                 The account page should open                |   As Expected  |   Pass  |
| 6    | Click on the Avatar              | File Explorer should open                                   |   As Expected  |   Pass  |
| 7    | Choose Image                     | Avatar should change to the appropriate image               |   As Expected  |   Pass  |
| 8    | Click on the 'Save Image' button | Image should be saved                                       |   As Expected  |   Pass  |
| 9    | Click on the 'Delete' button     | Image should be deleted. Standard image should be displayed |   As Expected  |   Pass  |
| 10   | Click on the 'Save Image' button | Image should be saved                                       |   As Expected  |   Pass  |

# Search Module

## TC_SEARCH_001: Search for the desired restaurant

## Test Data

Restaurant Name = Teddy

## Steps

| Step | Step Details                                  |                                 Expected Results                                 | Actual Results | Results |
|------|-----------------------------------------------|:--------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page                         | Site should open                                                                 | As Expected    | Pass    |
| 2    | Enter the Restaurant Name in the search field | The entered data should display in the field                                     | As Expected    | Pass    |
| 3    | Click on the 'Search' button                  | The search page opens. A list of restaurants with the desired name is displayed. | As Expected    | Pass    |

## TC_SEARCH_002: Search for the desired city

## Test Data

City = Lviv

## Steps

| Step | Step Details                 |                                 Expected Results                                | Actual Results | Results |
|------|------------------------------|:-------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page        |                                 Site should open                                |   As Expected  |   Pass  |
| 2    | Choose appropriate city      |                    Selected data should display in the field                    |   As Expected  |   Pass  |
| 3    | Click on the 'Search' button | The search page opens. A list of restaurants for the desired city is displayed. |   As Expected  |   Pass  |


## TC_SEARCH_003: Search for the desired city and restaurant

## Test Data

Restaurant Name = Teddy\
City = Lviv

## Steps

| Step | Step Details                                  |                                     Expected Results                                     | Actual Results | Results |
|------|-----------------------------------------------|:----------------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page                         |                                     Site should open                                     |   As Expected  |   Pass  |
| 2    | Enter the Restaurant Name in the search field |                       The entered data should display in the field                       |   As Expected  |   Pass  |
| 3    | Choose appropriate City                       | Selected data should display in the field                                                |   As Expected  |   Pass  |
| 4    | Click on the 'Search' button                  | The search page opens. A list of restaurants for the desired city and name is displayed. |   As Expected  |   Pass  |


## TC_SEARCH_004: Search with empty fields

## Steps

| Step | Step Details                 |                        Expected Results                        | Actual Results | Results |
|------|------------------------------|:--------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page        |                        Site should open                        |   As Expected  |   Pass  |
| 2    | Click on the 'Search' button | The search page opens. A list of all restaurants is displayed. |   As Expected  |   Pass  |

# Filters Module

## TC_FILTERS_001: Select restaurants by cuisine

## Test Data

Cuisines = International\
Cuisines = Polish

## Steps

| Step | Step Details                        |                      Expected Results                      | Actual Results | Results |
|------|-------------------------------------|:----------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page               | Site should open                                           | As Expected    | Pass    |
| 2    | Click on the 'Search' button        | The search page opens. A list of restaurants is displayed. | As Expected    | Pass    |
| 3    | Select cuisines                     | The certain cuisines is selected                           | As Expected    | Pass    |
| 4    | Click on the 'Apply filters' button | A list of restaurants with desired cuisines is shown       | As Expected    | Pass    |


## TC_FILTERS_002: Select restaurants by review rating

## Test Data

Min = 5\
Max= 5 

## Steps

| Step | Step Details                                              |                      Expected Results                      | Actual Results | Results |
|------|-----------------------------------------------------------|:----------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page                                     | Site should open                                           | As Expected    | Pass    |
| 2    | Click on the 'Search' button                              | The search page opens. A list of restaurants is displayed. | As Expected    | Pass    |
| 3    | Set minimum rating with Min. Set maximum rating with Max. | Review rating is set for the slide bar                     | As Expected    | Pass    |
| 4    | Click on the 'Apply filters' button                       | A list of restaurants with desired rating is shown         | As Expected    | Pass    |


## TC_FILTERS_003: Select restaurants by cuisine

## Test Data

Cuisines = International\
Cuisines = Polish

## Steps

| Step | Step Details                        |                      Expected Results                      | Actual Results | Results |
|------|-------------------------------------|:----------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page               | Site should open                                           | As Expected    | Pass    |
| 2    | Click on the 'Search' button        | The search page opens. A list of restaurants is displayed. | As Expected    | Pass    |
| 3    | Select cuisines                     | The certain cuisines is selected                           | As Expected    | Pass    |
| 4    | Click on the 'Apply filters' button | A list of restaurants with desired cuisines is shown       | As Expected    | Pass    |
| 5    | Click on the 'Reset filters' button | Filters are reset. A list of restaurants is shown.         | As Expected    | Pass    |


# Restaurant Module

## TC_RESTAURANT_001: Add restaurant to favourite

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$


## Steps

| Step | Step Details                                            |                                                 Expected Results                                                 | Actual Results | Results |
|------|---------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page                                   |                                                 Site should open                                                 |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button                            |                                            The login page should open                                            |   As Expected  |   Pass  |
| 3    | Enter Email and Password                                |                                   The entered data should display in the fields                                  |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button                            |                                 The user is logged in. The home page should open.                                |   As Expected  |   Pass  |
| 5    | Click on the 'Discover' button for the first restaurant | The restaurant page should display.                                                                              |   As Expected  |   Pass  |
| 6    | Click on the 'Add to favourite' button                  | The color of the heart should be changed to red                                                                  |   As Expected  |   Pass  |
| 7    | Click on the profile button                             | The profile page should open. The appropriate restaurant should display in the User favorite restaurants section |   As Expected  |   Pass  |


 Restaurant Module

## TC_RESTAURANT_002: Remove restaurant from favourite

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$

## Steps

| Step | Step Details                                            |                                                   Expected Results                                                   | Actual Results | Results |
|------|---------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page                                   |                                                   Site should open                                                   |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button                            |                                              The login page should open                                              |   As Expected  |   Pass  |
| 3    | Enter Email and Password                                |                                     The entered data should display in the fields                                    |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button                            |                                   The user is logged in. The home page should open.                                  |   As Expected  |   Pass  |
| 5    | Click on the 'Discover' button for the first restaurant | The restaurant page should display.                                                                                  |   As Expected  |   Pass  |
| 6    | Click on the 'Add to favourite' button                  | The color of the heart should be changed to red                                                                      |   As Expected  |   Pass  |
| 7    | Click on the profile button                             | The profile page should open. The appropriate restaurant should display in the User favorite restaurants section     |   As Expected  |   Pass  |
| 8    | Click on the 'Discover' button                          | The restaurant page should display.                                                                                  |   As Expected  |   Pass  |
| 9    | Click on the 'Remove from favourite' button             | The color of the heart should be changed to white                                                                    |   As Expected  |   Pass  |
| 10   | Click on the profile button                             | The profile page should open. The appropriate restaurant should disappear from the User favorite restaurants section |   As Expected  |   Pass  |


## TC_RESTAURANT_003: Open the restaurant site

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$

## Steps

| Step | Step Details                                            |                  Expected Results                 | Actual Results | Results |
|------|---------------------------------------------------------|:-------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page                                   |                  Site should open                 |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button                            |             The login page should open            |   As Expected  |   Pass  |
| 3    | Enter Email and Password                                |   The entered data should display in the fields   |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button                            | The user is logged in. The home page should open. |   As Expected  |   Pass  |
| 5    | Click on the 'Discover' button for the first restaurant | The restaurant page should display.               |   As Expected  |   Pass  |
| 6    | Click on the Website link in the Contact section        | Website of restaurant should open                 |   As Expected  |   Pass  |


## TC_RESTAURANT_004: Open restaurant reviews

## Test Data

Email = MehBruh11@service.domain\
Password = Secret123$

## Steps

| Step | Step Details                                            |                  Expected Results                 | Actual Results | Results |
|------|---------------------------------------------------------|:-------------------------------------------------:|:--------------:|:-------:|
| 1    | Navigate to home page                                   |                  Site should open                 |   As Expected  |   Pass  |
| 2    | Click on the 'Log in' button                            |             The login page should open            |   As Expected  |   Pass  |
| 3    | Enter Email and Password                                |   The entered data should display in the fields   |   As Expected  |   Pass  |
| 4    | Click on the 'Log in' button                            | The user is logged in. The home page should open. |   As Expected  |   Pass  |
| 5    | Click on the 'Discover' button for the first restaurant | The restaurant page should display.               |   As Expected  |   Pass  |
| 6    | Click on the 'Reviews' button                           | Reviews should open                               |   As Expected  |   Pass  |
