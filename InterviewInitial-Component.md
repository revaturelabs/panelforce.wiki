**## Lightning Component** 
     Name: InterviewInitial
     Description: Initial window after clicking 'conduct interview' on the Contact detail page.
     Fields:
          1. Contact (autopopulated) : refers to the associate (interviewed).
          2. Track (autopopulated)   : refers to the track associated with the associate.
          3. Date                    : Date of Panel.
          4. Comment                 : Text comment.
     Buttons:
          1. cancel : cancels.
          2. start : creates an Assessment record, Assessment Line Item record and opens interview window.

**## JavaScript Controller**
     Name: InterviewInitiallController
     Description: Contains events for the above mentioned buttons.

**## Apex Controller**
     Name: TrackController
     Description: Used to SOQL query for Contact and Track.  Also used to create Assessment and Assessment Line Item.
**## Apex Test**
     Name: testTrackController
     Description: Creates test data for TrackController.

**## Other documentation**
* Auradoc