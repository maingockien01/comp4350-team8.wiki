### Acceptance Tests for Course Management feature
[Acceptance test.pdf](https://github.com/maingockien01/comp4350-team8/files/14611241/Acceptance.test.pdf)

### Acceptance Tests for Course Management feature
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