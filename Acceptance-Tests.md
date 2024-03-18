### Acceptance Tests for Course Management feature
[Acceptance test.pdf](https://github.com/maingockien01/comp4350-team8/files/14611241/Acceptance.test.pdf)

### Acceptance Tests for Account Management feature
**1. Signup Page Navigation**
Test Steps:
- Step 1: Open the website.
- Step 2: Click on the "Register" button.
Expected Result: The user is directed to the signup page.

**2. Signup Form Submission** 
Test Steps:
- Step 1: On the signup page, fill in valid information including username, full name, and password.
- Step 2: Click on the "Signup" button.
Expected Result: The user is redirected to the login page.

**3. Login Page Navigation** 
Test Steps:
- Step 1: On the login page, ensure the URL is correct.
Expected Result: The URL should match the login page URL.

**4. Login Form Submission** 
Test Steps:
- Step 1: On the login page, enter the username and password provided during signup.
- Step 2: Click on the "Login" button.
Expected Result: The website should authenticate the user's credentials and redirect them to their home page.

**5. Home Page Display After Login** 
Test Steps:
- Step 1: After logging in, verify that the user is redirected to their home page.
Expected Result: The home page should display personalized content for the logged-in user.

**6. Error Handling - Invalid Credentials** 
Test Steps:
- Step 1: On the login page, enter invalid credentials (incorrect username/password).
- Step 2: Click on the "Login" button.
Expected Result: The website should display an error message indicating invalid credentials and prompt the user to try again.

**7. Error Handling - Missing Fields on Signup/Login**
Test Steps:
- Step 1: On the signup/login page, leave one or more required fields (username, full name, password) blank.
- Step 2: Click on the "Signup" button.
Expected Result: The website should display error messages indicating the missing fields and prompt the user to fill them in.

**8. Accessing User Profile Page**
Test Steps:
- Step 1: After logging in, click on the user icon.
- Step 2: From the drop-down menu, select the "Profile" option.
- Step 3: On the User Profile page, verify that the current username and full name are displayed.
Expected Result: The user is navigated to the User Profile page with their username and full name visible.

**9. Editing User Information**
Test Steps:
- Step 1: On the User Profile page, locate the fields for username, password, and full name.
- Step 2: Enter new information into one or more of the fields (e.g., new username and/or password and/or full name).
- Step 3: After entering new information, click on the "Update" button.
- Step 4: Verify that the updated user information (new username and/or password and/or full name) is displayed on the User Profile page.
Expected Result: The User Profile page reflects the changes made by displaying the updated user information.

**10. Error Handling - Invalid Inputs**
Test Steps:
- Step 1: Attempt to update the profile with invalid inputs (e.g., an empty username or password that doesn't meet the requirements).
- Step 2: Click on the "Update" button.
Expected Result: The website should display appropriate error messages and prevent the update if the inputs are invalid.

### Acceptance testing for calendar

#### Requirements
1. As a user, I want to view my calendar so that I know my class time.
2. As a user, I want to export my class schedule.

#### Acceptance Criteria
1. User can see the class timings in the calendar which are in sync with the active courses.
2. User can easily navigate to the export button and can download the timetable as a .ics file.

#### Tests
1. **Check classes on calendar**
    
    Test Scenario:
    * Navigate to the login page
    * Select register option
    * Fill up the registration form with the data: Username: "test_user", Full Name: "Test User", Password: "test_user".
    * Next, login using these details.
    * Navigate to the calendar.
    * Select the Add/Drop Courses on the navigation bar.
    * Enter "1" as section ID and click Add.
    * Move to calendar page.

    Expected outcome:
    * Intially the caldendar is empty and after adding the section, user can see the "Introduction to Probability" course in the calendar.

    Actual outcome:
    * User sees an empty calendar intially and then after adding the section, "Introduction to Probability" course is visible in the calendar.

    Status: **Pass**
    
    Comments: No issues found

2. **Export calendar**

    Test Scenario:
    * Navigate to the login page.
    * Login using: Username: "test_user" and Password: "test_user".
    * Move to the calendar page.
    * Click "Export" button on the top right of the calendar.

    Expected outcome:
    * A file named "schedule.ics" is downloaded, which can be opened in a calendar application.

    Actual outcome:
    * "schedule.ics" file is downloaded which can be opened in a calendar application.

    Status: **Pass**

    Comments: The .ics file can be loaded on a calendar application and it correctly reflects the class timings. 

### Roadmap features

Pre-step: Log in as user

#### Degree roadmap

Step 1: Open the website
Step 2: Click `Roadmap` button on Navigation bar
Step 3: Click on `Select Degree` input
Step 4: After list of degrees drops down, click on the degree
Step 5: Expecting a list of recommended courses show up
Step 6: Hover on courses, selected course will be purple, while prerequisites will have blue

#### Personal roadmap
Step 1: Open the website
Step 2: Click `Personal Roadmap` button on Navigation bar
Step 3: Expecting a list of picked courses show up. Empty if users have no courses picked.
Step 4: Click on `Select a course` to see the course
Step 5: Select a course from the drop down
Step 6: See courses
Step 7: Click add to Roadmap
Step 8:
- Case 1: Successful. New courses show up in roadmap
- Case 2: Prerequisites requirements does not meet, alert error.
- Case 3: Courses already existing in roadmap, alert error.
Step 9: Click on x button on course chip to remove course from roadmap
Step 10:
- Case 1: Course is prerequisite for others in roadmap, alert error.
- Case 2: Successful, courses are removed.
Step 11: Click on button "Save" to save the roadmap
