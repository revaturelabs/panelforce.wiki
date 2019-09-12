
Provides the layout of the Conduct Panel tab on the Contact record page. Auto-populates most fields when Start Interview button is clicked. Also, creates an PH_Assessment__c associated with the contact.
  * Apex Controller: ConductPanelApexController
  * Calls shaneRefactor component, passing it the contact Id and assessment Id



### # ****PLEASE NOTE:  Need to ensure security in Apex with isCreatable and isUpdatable.****

PLEASE DELETE VALIDATION RULE for InterviewDuration__c on PH_Assessment__c.

// before interview starts 

Conduct pannel tab starts with empty form.

Start button starts or restarts timer.

Start button creates NEW PH_Assessment__c if AssessmentId is null.

Associate is prefilled from recordID passed to Apex from component.

TrainingTrack__c is prefilled by querying for last PH_TrainingAssignment__c and using relationships to find training track.

Interview_Date__c is prefilled with today.

Interview_Start__c is prefilled with current time.

Panelist__c is prefilled after insert by 2nd query for owner.  Record is updated after Panelist__c is set to owner.

// during interview (after started, before ended)

All changes and button clicks saves PH_Assessment__c.

PH_Assessment__c autosaves every 5 seconds.

Start button does NOT do anything. (helper.setNewTimeForAssessment(component) and apexSetNewStartTime not being used.)

Stop button stops timer, fills in Interview_End_Time__c, and calculates interview duration, updates PH_Assessment__c record.

Cancel button deletes current PH_Assessment__c.  (Redirects page to prevent buttons from being pushed.)

// after interview is ended. 

End button still retains function (see above).

Start button does not work. 

Cancel button STILL ACTIVE and will delete current PH_Assessment__c record.  (Redirects page to prevent buttons from being pushed.)
 