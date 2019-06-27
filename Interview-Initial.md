**## Lightning Component** 
     Name: InterviewInitial
     Description: Initial window after clicking 'conduct interview' on the Contact detail page.
     Fields: Contact (text), Track (autopopulated), Date, Comment (text).
     Buttons:
          cancel : cancels.
          start : creates an Assessment record, Assessment Line Item record and opens interview window.
**## JavaScript Controller**
     Name: InterviewInitiallController
     Description: Contains events.
**## Apex Controller**
     Name: TrackController
     Description: Used to SOQL query for Contact and Track.  Also used to create Assessment and Assessment Line Item.
**## Apex Test**
     Name: testTrackController
     Description: 

**## Other documentation**
