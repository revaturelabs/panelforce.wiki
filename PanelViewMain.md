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
Saves the panel that was just finished as well as retrieves the track and number of assessments that the candidate has taken.
### Methods
1. **saveAssessment**: This saves the current panel and related panel categories.
2. **getTrack**: This retrieves the correlated track of the current panel.
3. **getNumberofTries**: This retrieves the number of tries that a candidate has taken to pass a given panel.
## Apex Test
### Name: 
PanelCategoriesTest.cls
### Description: 
Tests the panel categories class utilizing test single.
### Test Methods
1. **pTest**: Calls the getTrack and getNumberofTries methods of the PanelCategories class and passes a candidates id to them. It also calls the saveAssessment method and passes created panel categories and assessment to it. The tests are verified with assertEquals method evocations.
## Other documentation
### Utilized the following files.
* PanelViewMain.cmp
* PanelViewMain.auradoc
* PanelViewMain.cmp-meta.xml
* PanelViewMain.css
* PanelViewMain.design
* PanelViewMain.svg
* PanelViewMainController.js
* PanelViewMainHelper.js
* PanelViewMainRenderer.js
* PanelCategories.cls
* PanelCategories-meta.xml
* PanelCategoriesTest.cls
* PanelCategories-meta.xml