# Lightning Component
**Name**: 
InterviewMainMisc.cmp

**Description**:
This component holds the text field which mandates a user to enter a comment if the interview was failed. It also contains two buttons called pass or fail that allows the interviewer to give a final grade on the interview.
This component also has three more buttons: Terminate which allows for the termination of an interview.
Time Stamp which is supposed to take the current time the button was clicked so an interviewer can mark the point in time a specific candidate failed a question.
This allows for easier assessment of the candidates performance and the points he did wrong.
The third button is the Pause/Start button which allows the interviewer the ability to pause and continue the interview if need be.

**Fields**:
* **InterviewAppStateEvent**: This is a handler that handles the app state event fired by InterviewAppStateEvent.evt
* **InterviewMainEvent**: This is a handler that sets the current line item from an integer gotten in the event InterviewMainEvent.evt
* **togglebtn**: Boolean field that handles the Pause / Start functionality.
* **pauseStartList**: This stores a list of pause start time pairs to get the difference between pause and start times.
* **timeStampList**: A list supposed to take the point in time the time stamp button was clicked.
* **commentAtt**: Holds comments.
* **totalInterviewTimeList**: A list to hold the total calculated time of the interview.
* **errorM**: Boolean to help display the modal to show error messages.
* **openModal**: Used to open up the modal to verify closing of the page.
* **assessment**: This hold the PH_Assessments__c Object.
* **lineItemIndex**: This hold the index of the current line item.
* **lineItemCategories**: This holds AssessmentLineItem__c[] object array.
* **pass**: The lightning pass button.
* **fail**: The lightning fail button.
* **comment**: The lightning comment button.
* **Terminate**: The lighting terminate button.
* **timeStamp**: The lightning timestamp button.
* **startTime**: the lightning pause start toggle button.

# JavaScript Controller
**Name**: InterviewMainMiscController.js

**Description**: This controller holds all the functions used to communicate with the events on the client side.

**Functions**:
* **autoTimer**: This listens to the app state event and is supposed to generate a time stamp at the start of the interview, And take another when the interview is terminated.
* **terminate**: This terminates the page.
* **timeStamp**: Stores pause start time in timeStampList.
* **startTime**: This handles the Pause/Start toggle buttons and stores it in a list called pauseStartList.
* **openModal**: Opens terminate confirmation modal.
* **closeModal**: Closes terminate confirmation modal.
* **openErrorModal**: Opens ups the error modal when fail is clicked with not comment.
* **closeErrorModal**: Closes the error modal.
* **closeModal2**: Sends Interviewed__c, status__c, comments, pass and fail to the apex controller.
* **setCurrentLineItem**: Gets the event current and lineItemCategories and sets the lineItemIndex and 


# Apex
**Name**: InterviewMainMiscApexController

* **Description**: This handles the Apex logic that interacts with salesforce.

* **Functions**: 
* **insertTimeStamp**: Inserts the time stamps associated with the PH_Assessment__c ID to salesforce.
* **totalTimeDiff**: Used to calculate the time difference related to the PH_Assessment__c ID.
* **updateCategory**: An Assessment Line Item is passed in the parameters and it is updated.

