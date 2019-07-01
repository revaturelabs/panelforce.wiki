## Lightning Component
### Name:
InterviewMain.cmp

### Description:
The main component for the interview stage of the panel.
Displays the progress bar, scoring, and rating components as well as buttons to switch between the different categories
as well as the finish button.
### Fields:
1. **Categories**: The list of AssessmentLineItems that is given to the child components.
2. **Current**: (Integer) The current index for Categories, also given to child components.
3. **Category**: The current category based on Current. 
### Buttons:
1. **Back Button**: Changes the current category by decrementing the current index. The button is disabled if the index is 0. 
2. **Forward Button**: Changes the current category by incrementing the current index. The button is changed to the finish button if the current index is at the end of the categories list.
3. **Finish Button**: Fires the event to end the interview and sends the results to Panel View component. This replaces the forward button if the current index is at the end of the categories list.
## JavaScript Controller
### Name:
InterviewMainController.js

### Description:
Controller class to handle the changing of categories in the component.

### Functions:
* **doInit**: Initializes the component with default values.
* **appStateChange**: Changes the state of the app after pressing the finish button.
* **categoriesSetup**: Called when the app state is changed to the InterviewMain. Sets the list of categories.
* **categoriesChange**: Called when pressing the forward and back buttons. Changes the current index and category as well as making any changes to the buttons as necessary.
* **indxChange**: Called after changing categories through the progress bar. Acts similarly to categoriesChange.
## JavaScript Helper
### Name:
InterviewMainHelper.js

### Description:
Helper class to assist InterviewMainController. 

### Functions:
* **changeEvent**: Function to set the current index and categories in the event to send to the child components.
* **buttonChange**: Function to update the right button of the component to become the finish or forward button depending on if the forward or back button was pressed.
## Style
### Name:
InterviewMain.css

### Description:
Styles the component and list items