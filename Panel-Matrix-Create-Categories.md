# Lightning Component

### Name:

PanelMatrixCreateCategories.cmp

### Description:

This component gives trainers the ability to create different categories for individual tracks. You can edit and delete these categories in addition to set the name and maximum score for each. 

### Fields:

1. **Name:** The name of the category that is being edited or created.
2. **Max Score:** The maximum score that can be achieved for that category.

### Buttons:

1. **Add New:** Opens modal for creating new category.
2. **Edit:** Opens modal to edit category.
3. **Delete:** Removes category from page.

# JavaScript Controller

### Name:

PanelMatrixCreateCategoriesController.js

### Description:

Handles data loading, button clicks and category editability.

### Functions:

1. **doInit:** Initialization function for getting categories from database.
2. **editCategory:** Function for handling editing a category.
3. **deleteCategory:** Function for removing categories from category list.
4. **createCategory:** Function for creating categories.
5. **viewModal:** Opening the modal.
6. **closeModal:** Closing the modal.

# JavaScript Helper

### Name:

PanelMatrixCreateCategoriesHelper.js

### Description:

Helper file that allows me to reuse all of my javascript functions through the component. Contains all of the functions that are passed into PanelMatrixCreateCategoriesController.js

### Functions:

1. **scoreErrorHelper:** Checking if total score is over 100.
2. **totalScoreHelper:** For loop for calculating total score of all categories.

# Style
### Name:

PanelMatrixCreateCategories.css

### Description:

Styles the component and list items.