### Class Diagram:
![](https://www.lucidchart.com/publicSegments/view/ab941442-de9f-4d88-beea-775174dbb138/image.png)
### Use Case Model: 
![](https://www.lucidchart.com/publicSegments/view/9c8ba09e-2f9d-4f8f-ad66-24d136f40e43/image.png)


### Use Case Scenarios:
---



#### Use Case:​ Login to system via the login page - allows access to site
##### Primary Actor: ​
All site users
##### Goal in Context: ​
To login to the site’s system using a unique username and password
##### Preconditions: ​
System must be fully configured; appropriate usernames and passwords must be obtained.

##### Trigger:
​A student, TCNJ CELR staff, or Organization member attempts to use the system
##### Scenario:
- User enters username
- User enters password
￼- System checks if user username/password entered is in database
- If not in database, system prompts user to reenter
- If successful, user is logged on

##### Exceptions:
- Username or Password is not recognized
 * Priority: ​High priority, to be implemented after basic functions
 * When Available: ​1st increment
 * Frequency of Use: ​Moderate to high frequency
 * Channel to Actor: ​Interface, PC based browser
 * Secondary Actors: ​none
 * Channel to Secondary Actors: ​N/A

---
#### Use Case:​ View list of opportunities
##### Primary Actor: ​
All site Users(Admin, Volunteer, Organization)
##### Goal in Context:​
To view all the upcoming opportunities created by Organizations or Admin
##### Preconditions: ​
There are opportunities in the database to view; opportunities have locations/organization/date fields filled out
##### Trigger: ​
The user would like to view upcoming opportunities

##### Scenario:
- Users are logged on
- User clicks ‘opportunity’ tab in menu
- User can view upcoming opportunities
 * Filter by date
 * Filter by organization
 * Filter by location
 * System displays all opportunities by date by default

---
#### Use Case ​(Revised)​:​ View list of organizations
##### Primary Actor:
All site Users ​Users(Admin, Volunteer, Organization)
##### Goal in Context: ​
To view all the approved Organizations
##### Preconditions: ​
Organizations have created accounts and profiles
##### Trigger: ​
The user would like to view organizations
##### Scenario:
- User is logged on
- User clicks ‘organizations’ tab in menu
- User can view list of organizations currently seeking volunteers
 * Filter by type of work
 * Filter by type of organization
 * Filter by location of volunteer work organization is offering
- System displays all organizations in alphabetical order by default


##### Open Issues:
​Filtering is not available in this implementation.

---
#### Use Case: Favorite opportunities
##### Primary Actor: ​
Logged in student user
##### Goal in Context:
​Allow a student to mark a specific opportunity in order to return to it easily at a later time.
##### Preconditions: ​
There are opportunities in active need of volunteers, and a student is logged in to their account
##### Trigger:
​A student would like to favorite an opportunity for later
##### Scenario:
- A student has logged into their account
- A student selects a volunteer opportunity to view
- A student selects to favorite the opportunity in order to view it again later
- If a student is not logged in at this point, see use case “Login to system”

---

#### Use Case:​ Organizations create opportunity
##### Iteration: ​
1st
##### Primary Actor:
​Organizations looking for volunteers
##### Goal in Context: ​
Allow any organization to apply to be on the site, but allows TCNJ CERL to control what organizations have access to student volunteers
##### Preconditions: ​
An organization wants to obtain TCNJ student volunteers, and sends in an application
##### Trigger: ​
An organization creates a new opportunity
##### Scenario:
- Organization desires student volunteers from TCNJ
- Organization representative may or may not be logged onto site
- Representative selects “new opportunity”
- Representative fills out and submits form
- If the organization is approved by admin, the opportunity will be visible

---
#### Use Case:​ Update info
##### Primary Actor:
​Organization representative or TCNJ CERL admins
##### Goal in Context:
​If an opportunity was posted incorrectly to the site, or more details have been given, then either the organization or a CERL employee may update the volunteer opportunity listing Preconditions: ​An opportunity on the opportunity list becomes outdated, and a user with the proper permissions wishes to update it
##### Trigger: ​
A TCNJ CERL admin or an organizational representative attempts to update an opportunity Scenario:
- User must log in
- User must have proper admin or organization account privileges
- User selects an opportunity they wish to edit
- User may change the details of this opportunity

---

#### Use Case:​ Organization makes profile
##### Primary Actor: ​
Organization Representative
##### Goal in Context: ​
Allow an organization to create a profile, have an account, and have easier access to editing their opportunities and posting new ones.
##### Preconditions: ​
An organization wishes to apply to post opportunities on the site
￼￼
￼##### Trigger: ​
Organization receives approval to make a profile Scenario:
- Organization receives approval to create a profile
-  Organization representative logs onto site
-  Representative navigates to blank profile template
-  Representative edits profile page
 * Adds organization’s basic information
 * Organization Name
 * Organization Statement
 * Organization Type
 * Adds links to organizations sites

---

#### Use Case:​ Organization makes account
##### Primary Actor: ​
Organization Representative
##### Goal in Context: ​
Allows organizations to login to system to be able to apply to create opportunities, edit opportunities, or delete opportunities
##### Preconditions:
​Organization wants to post opportunities to site
##### Trigger: ​
An organization wants to post an opportunity, which requires the creation of an account for them
##### Scenario:
- An organization submits an application to post their opportunity on the site
- An organization's application is approved, and an account is created for them

##### Exceptions:
- Organization does not fill in all the fields to create opportunity
- Organization password/username inadequate
￼
---

#### Use Case (​Revised​):​ Volunteer makes account
##### Primary Actor: ​
TCNJ student volunteer
##### Goal in Context: ​
Allows volunteers to login to system to be able to apply to search and favorite opportunities
##### Preconditions: ​
Student wants to volunteer and search for community service opportunities
##### Trigger: ​Student clicks button to create account
##### Scenario:
- Volunteer wants to use SERVD's services to search for community service opportunities

---

#### Use Case:​ Admin reviews organization
##### Primary Actor: ​
TCNJ CERL employee (admin)
##### Goal in Context: ​
Allow admins to view, evaluate, and decide if an organization should be approved, and their opportunities posted to the site
##### Preconditions:
​An admin is logged on and wishes to approve or delete an organization
##### Trigger: ​
“Review Applications” is selected while logged onto an admin profile
##### Scenario:
- Admin user logs on
- “Review Applications” is selected
- A specific organization’s opportunity application is selected
 * opportunity application is approved, the opportunity is created and allowed to be added to the opportunity list
 * opportunity application is not approved, and is deleted

##### Open Issues: ​
Organizations must be informed when applications are either approved or denied

---

#### Use Case:​ ​Delete opportunity
##### Primary Actor: ​
TCNJ CERL employee (admin), Organization
##### Goal in Context: ​
To allow the website to be updated, so that old or irrelevant opportunities may be deleted from the opportunity list
##### Preconditions: ​
A user with admin privileges logs onto the site and wishes to delete an opportunity form the opportunity list
##### Trigger: ​
On the opportunity list, a user with proper privileges selects “Delete opportunity”
##### Scenario:
- An Admin logs onto the site
- Navigates to opportunity List page
- Selects “Delete opportunity” option
- Selects an opportunity to delete from the list
- opportunity is deleted

---

#### Use Case (​Revised​):​ ​Delete account
##### Primary Actor:
​Users (Students and Organizations)
##### Goal in Context: ​
To allow the removal of accounts from the site
##### Preconditions: ​
An user with either an account they own or admin privileges wishes to delete an account
##### Trigger: ​
On an account page, “delete account” is selected
##### Scenario:
- A user wishes to delete their account, and is logged in
- Navigates to account page
- Selects “Delete Account”
- Asked to confirm action of deleting account
 * User selects yes and the account is deleted
 * User selects cancelled, and the action is cancelled

##### Open Issues:
- Admins can't delete other accounts

---

#### Use Case:​ ​Logout
##### Primary Actor: ​
Users
##### Goal in Context: ​
To allow users to log out of their accounts
##### Preconditions: ​A user is finished using their account on the application and wish to log out Trigger: ​On any page, “Logout” is selected

##### Scenario:
- A user wishes to log out
- Selects “Logout”
- User is prompted with a confirmation request
 * Select “confirm”, the user is logged out
 * Select “cancel”, the user stays logged in