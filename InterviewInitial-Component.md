**## <h2>Lightning Component</h2>** <br>
     **Name**: InterviewInitial <br>
     **Description**: Initial window after clicking 'conduct interview' on the Contact detail page.<br>
     **Fields**:<br>
          1. Contact (autopopulated) : refers to the associate (interviewed).
          2. Track (autopopulated)   : refers to the track associated with the associate.
          3. Date                    : Date of Panel.
          4. Comment                 : Text comment.
     **Buttons**:<br>
          1. cancel : cancels.
          2. start : creates an Assessment record, Assessment Line Item record and opens interview window.
<br>
**## JavaScript Controller** <br>
     **Name**: InterviewInitiallController <br>
     **Description**: Contains events for the above mentioned buttons. <br>
<br>
**## Apex Controller** <br>
     **Name**: TrackController <br>
     **Description**: Used to SOQL query for Contact and Track.  Also used to create Assessment and Assessment Line Item. <br>
<br>
**## Apex Test** <br>
     **Name**: testTrackController <br>
     **Description**: Creates test data for TrackController. <br>
<br>
**## Other documentation** <br>
* Auradoc <br>