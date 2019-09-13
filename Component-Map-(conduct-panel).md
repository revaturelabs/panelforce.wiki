* ConductPanelWrapper.cmp - Provides width for the entire component  
  |
  * ConductPanel.cmp - Apex Controller: ConductPanelApexController; takes Id of Associate being paneled; creates assessment  
    |
    * PanelCategoryList.cmp - Apex Controller: CreateAliController; takes associate id and assessment id; creates assessment line items and associates them with the new assessment  
      |
      * PanelCategoryListItem.cmp - takes list of assessment line items and the assessment id; Iterates through list of assessment line items and creates an accordion section for each  
        |
        * PanelCategoryListInput.cmp - Apex Controller: AssessmentLineItemController; takes an assessment line item; provides a form in each lightning accordion section  
        
        * TimeStampButton.cmp - Apex Controller: createTimestampController; takes assessment id and panel category for the assessment line item; creates a timestamp record whenever the button is clicked which indicates where an associate lost points during the assessment.
