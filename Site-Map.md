## URLs
/  
/signup/  
/login/  
/queue/  
/profile/  
/management/  
/management/shifts/  
/management/sites/  
/management/certifications/  
/management/permissions/  



## Pages

**Home**  
Route: /  
Allowed Users: All  
Purpose: provides information for prospective clients  
Key Features:
* tell what VITA is about
* tell clients if they qualify
* tell when and where clients can make an appointment
* tell what the process looks like when clients come to get help

Secondary Features:  



**Appointment Signup**  
Route: /signup/  
Allowed Users: All  
Purpose: allows clients to provide some information and make an appointment  
Key Features:
* Ability to select date, time, and location of appointment
* Form validation
* Form submission confirmation
* Redirection to Home

Secondary Features:  



**Login**  
Route: /login/  
Allowed Users: All  
Purpose: allows volunteers and site coordinators to login  
Key Features:
* Allow user to log in
* Link for users to register if they are not already
* Confirmation of authentication
* Redirection on login

Secondary Features:  



**Public Queue**  
Route: /queue/  
Allowed Users: All  
Purpose: allows clients to see where they are in line
Key Features:
* Header:
  * Current time
* Number of volunteers working
* Ordered list of names:
  * FirstName LastInitial
  * Estimated wait time
* Can choose what site the information is for

Secondary Features:  



**Private Queue**  
Route: /queue/  
Allowed Users: Any authenticated volunteer  
Purpose: Similar to public queue, but with additional functionality  
Key Features:
* View full appointment information for any appointment for given date, this includes the full name of the client
* Reschedule appointments
* Cancel appointments
* Remove appointments from the queue
* Can choose what site the information is for (default to whatever site that volunteer is signed up to work that day)  

Secondary Features:
* Say what time they ended working on the appointment



**Profile**  
Route: /profile/  
Allowed Users: Volunteers  
Purpose: gives volunteers access and the ability to edit their personal information and settings in the system.  
Key Features:
* Name (editable)
* Email (editable)
* Personal certifications (ex. can speak Spanish) (editable)
* Verified certifications
* Shifts
* Currently signed up shifts
* Ability to sign up for more shifts

Secondary Features:
* Profile picture
* How many appointments they’ve done (other fun statistics)



**Site Admin Manager**  
Route: /management/  
Allowed Users: SiteAdmins  
Purpose: lists the tools available solely to a site admin  
Key Features:
* List of tools
  * Edit shifts
  * Edit sites
  * Verify certifications

Secondary Features:
* <Feature 2>



**Edit Shifts**  
Route: /management/shifts/  
Allowed Users: SiteAdmins  
Purpose: Enables site admins to input the scheduled shifts for a site  
Key Features:
* Ability to add a shift for a site on a given day between a time interval

Secondary Features:
* Ability to see how many people have signed up for the shift? 
* Ability to edit a shift (as long as no one has signed up?)



**Edit Sites**  
Route: /management/sites/  
Allowed Users: SiteAdmins  
Purpose: Enables site admins to create / edit site information  
Key Features:
* Ability to edit site information (address, phone number, the name, whether or not it’s appointment only)

Secondary Features:
* Ability to create a new site



**Verify Volunteer Certifications**  
Route: /management/certification/  
Allowed Users: SiteAdmins  
Purpose: allows siteadmins to verify a volunteer’s certification to help prepare taxes  
Key Features:
* List of volunteers
* Ability to select volunteer
* Ability to verify a volunteer’s certification(s)

Secondary Features:



**Permissions**  
Route: /management/permissions/  
Allowed Users: SiteAdmins/ Moody  
Purpose: allows SiteAdmins/Moody to change a volunteer’s permissions  
Key Features:
* Ability to grant any volunteers any of the permissions
* People can’t revoke their own permissions
* Nobody can revoke any of Moody’s permissions

Secondary Features:
* Clone permissions from someone else



## Components
**nav**  
The nav bar included at the top of each page. Re-formats for mobile devices and has additional content when there is a user logged in.