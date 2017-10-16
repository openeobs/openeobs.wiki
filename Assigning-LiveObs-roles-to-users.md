The LiveObs application has the following roles (ordered by permission level):

Role|Activities
----|----------
HCA | Take Observations
Nurse | Take Observations, Carry out Escalation Tasks
Shift Coordinator | Manage allocation of staff to beds, Manage users, Place patients in beds, Manage patient visit, Print Report
Doctor | Take Observations, Carry out Escalation Tasks
Senior Manager | Print Report
System Administrator | Manage users, Manage data in system
Super User | Manage system

If the client has LiveObs integrated with their Active Directory / LDAP server then when users first log in they are assigned the HCA role (as this is the lowest permissions group). Typically the Shift Coordinator would then use the Account Administration section of the app to assign the appropriate role to the user so they can then use the app accordingly.

If the client does not have LiveObs integrated with their Active Directory / LDAP server then user roles will be set as part of the user's account creation.

In both scenarios there may still be a need to adjust roles for existing users as their responsibilities change.

# Assigning roles to a user via Account Administration (Shift Coordinator only)
1. Log into the desktop application
1. Under Ward Management click the Account Administration menu item
1. You'll be shown a list of users in the system. You can search for the user by name or login via the search box in the top right corner
1. Click the list item for the user you want to assign a role to. This will open their user record
1. Once on the user record press the Edit button in the top left corner of the form, this will put the user record in edit mode
1. In the Roles input you can now enter the following values (you cannot assign a role at a higher permissions level than yourself)
  1. HCA
  1. Nurse
  1. Shift Coordinator
7. Press Save to save the users record. This will assign the role to the user
8. The user may need to refresh their browser for the changes to take affect.

> You can only assign roles to users that are on the same level or below the role you currently hold i.e. Shift Coordinators cannot make users System Administrators

# Assigning roles to a user via Open eObs Users (System Administrators only)
1. Log into the desktop application
1. Under Ward Management click the Open eObs Users menu item
1. You'll be shown a list of users in the system. You can search for the user by name or login via the search box in the top right corner
1. Click the list item for the user you want to assign a role to. This will open their user record
1. Once on the user record press the Edit button in the top left corner of the form, this will put the user record in edit mode
1. In the Roles input you can now enter the following values (you cannot assign a role at a higher permissions level than yourself)
  1. HCA
  1. Nurse
  1. Shift Coordinator
  1. Doctor
  1. Senior Manager
  1. System Administrator
1. Press Save to save the users record. This will assign the role to the user
1. The user may need to refresh their browser for the changes to take affect.