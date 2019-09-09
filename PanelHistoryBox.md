**## Lightning Component** 
* Name: PanelHistoryBox
* Description: The Box display for previous panel assessments. Combines both the PanelHistoryButtonComponent and AssessmentHistory component.

* Fields: 
1. panels : PH_Assessment__c[] - List of all assessments taken by the contact
2. firstPanel : PH_Assessment__c - Grabs the first assessment. NOT USED
3. contactID : ID - the id of the current contact passed in from PanelHistory

**## JavaScript Controller** 
* Name: PanelHistoryBoxController
* Description: Makes a server side call to getAssessments in the AssessmentHistoryController. Returns all Assessments

**## Apex Controller** 
* Name: AssessmentHistoryController
* Description: Returns all assessments from the current contact