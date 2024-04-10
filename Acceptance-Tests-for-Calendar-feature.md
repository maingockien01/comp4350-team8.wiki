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