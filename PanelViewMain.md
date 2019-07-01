## Lightning Component
### Name: 
PanelViewMain.cmp
### Description: 
The final user interface that a panelist sees before concluding the panel.
### Fields: 
1.  **Candidate Name**: Displays the name of the current candidate who is taking the panel.
2.  **Number of Tries**: Displays the number of tries that this particular candidate has including the current panel.
3.  **Track Name**: Displays the track name of the current track the candidate is on.
### Buttons: 
1. **Save**: This allows the saving of the panel and it's associated panel categories.
## JavaScript Controller 
### Name: 
PanelViewMainController.js
### Description: 
The javascript controller that provides the functionality of this user interface. It listeners to two events (updateAssessment and updateCategories) as well as saves the panel that was just conducted.
### EventListeners:
1. **updateAssessmentEvent**: This listens to the event that passes assessment data to be saved.
2. **updateCategoriesEvent**: This listens to the event that passes panel category data to be saved.
### Button onClick Actions
1. **Save**: This allows the calling of the Apex controller to save the current panel and correlating panel categories.
## Apex Controller
### Name: 
PanelCategories.cls
### Description: 
## Apex Test
### Name: 
PanelCategoriesTest.cls
### Description: 
## Other documentation