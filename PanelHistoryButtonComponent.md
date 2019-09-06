**## Lightning Component** 
* Name: PanelHistoryButtonComponent
* Description: Displays clickable buttons of topics to repanel
* Fields: 
1. failedPanels : AssessmentLineItem__c[] - A list of all the topics to repanel
2. assessment : PH_Assessment__c - The current Assessment that is going to be displayed
3. contactId : Id - The id of the contact record page that the current user is on

**## JavaScript Controller** 
* Name: PanelHistoryButtonComponentController
* Description: Grabs the assessment and contact Id from the component. Calls the helper method which makes a server side call to grab all the failed Assessment Line Items

**## Apex Controller** 
* Name: Assessment Controller
* Description: Takes in a PH_Assessment__c and a contact Id. Returns a list of Assessment Line Items that have the status failed

**## Apex Test** 
* Name: 
* Description: 
**## Other documentation**