## Lightning Component
### Name: 
PanelViewCategories.cmp
### Description: 
Displays panel results as a list of Category, Score, Pass/Fail (icon), and comments for each category (lineItemAssessment).
### Fields:
1. **Search:** Filters which categories are displayed by name. Case insensitive.
2. **Score:** Displays the score received over the max score, read-only. When clicked, changes the text to score only and becomes editable.
3. **Comments:** Displays the comments given by interviewer, read-only. When clicked, becomes editable.
### Buttons:
1. **All:** Filter includes both passing and failing categories.
2. **Pass:** Filter only shows passing categories.
3. **Fail:** Filter only shows failing categories.


## JavaScript Controller
### Name:
PanelViewCategoriesController.js
### Description:
Handles data loading, filtering, button clicks, label editability, and comment visibility.
### Functions:
1. **loadList:** Called when page loads, filter text changed, or button state changed. Loads lineItemAssessments, filters them and calls the addListItem helper function to populate the list.
2. **buttonClick:** Called when a button is clicked. Sets the appropriate styling and changes button state accordingly.
3. **labelClick:** Called when score or comment is clicked on. Enables editing.
4. **labelBlur:** Called when score or comment is blurred. Disables editing.
5. **liClick:** Called when a lineItemAssessment list item is clicked. Hides/displays comment accordingly.


## JavaScript Helper
### Name:
PanelViewCategoriesHelper.js
### Description:
Handles loading of a lineItemAssessment into the list.
### Functions:
1. **addListItem:** Called from loadList. Creates a collection of lightning components that compose a list item. This includes Name, Score/MaxScore, Pass/Fail, and comment. This list item gets added to the list (v.body)

## Style
### Name:
PanelViewCategories.css
### Description:
Styles the component and list items