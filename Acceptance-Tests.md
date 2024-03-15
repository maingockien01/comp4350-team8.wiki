### Acceptance Tests for Course Management feature
[Acceptance test.pdf](https://github.com/maingockien01/comp4350-team8/files/14611241/Acceptance.test.pdf)

### Accpetance tests for Account Management feature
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