**## Lightning Component**
* Name: AssessmentHistory
* Description: Displays data table with read-only fields that will show information from the assessments; the attempt, date, panelist, and status. As well as making the attempt clickable to navigate to the assignment it belongs to. 

* Fields:
1. columns : List-
2. data : PH_Assessment__c[]- list of all the assessment for the contact, this is being passed in from PanelHistoryBox.
3. assessment : PH_Assessment__c- 
4. contactId : Id- The id of the contact record page that the current user is on.

**## JavaScript Controller**
* Name: AssessmentHistoryController
* Description: 

**## Apex Controller**
* Name: AssessmentHistoryController
* Description:

**## Apex Test**
* Name: AssessmentHistoryControllerTest
* Description:

**## Other documentation**