**## Lightning Component**
* Name: AssessmentHistory
* Description: Displays data table with read-only fields that will show information from the assessments; the attempt, date, panelist, and status. As well as making the attempt clickable to navigate to the assignment it belongs to. 

* Fields:
1. columns: List- Used in creating a data table, this is used to hold the values of the columns that will be displayed.
2. data: PH_Assessment__c[]- list of all the assessment for the contact.
3. assessment: PH_Assessment__c- assessment for the contact, this is being passed in from PanelHistoryBox.
4. contactId: Id- The id of the contact record page that the current user is on, this is being passed in from PanelHistoryBox.

**## JavaScript Controller**
* Name: AssessmentHistoryController
* Description: Creates information for the data table. Creates the columns that will appear, also grabs one assessment to appear as data for the table. Also has a method that fire event when an attempt is clicked so a user can be taken to the record page. 

**## Apex Controller**
* Name: AssessmentHistoryController
* Description: Allows functionality for retrieving a List of Assessments that belong to a particular Contact.

**## Apex Test**
* Name: AssessmentHistoryControllerTest
* Description: Allows one to retrieve a Contact known to have Assessments from the database, then tests to see if one can
* use AssessmentHistoryController to retrieve a List of Assessments from the Contact Id known to have Assessments.

**## Other documentation**