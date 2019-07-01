PanelViewTrackMisc

# **Contents:** <br />
**1. Total Score** <br />
**2. Result** <br />
**3. Soft Skills** <br />
**4. Overall Feedback** <br />
**5. Type of Associate** <br />
**6. Recording Type** <br />
**7. Recording Consent** <br />
**8. Interview Date** <br />
**9. Interview Time** <br />
**10. Interview Duration** <br />
**11. Interview Mode** <br />
**12. Internet Connectivity** <br />
**13. Recording Link URL** <br />
**14. Panel History** <br />
**15. Important Notes** <br />
***

### **1. Total Score**
Displays the total score of the current panel. The total score still needs to be passed in by the previous component.
***

### **2. Result**
Marks that the person passed panel overall.
***

### **3. Soft Skills**
Marks that the person passed soft skills.
***

### **4. Overall Feedback**
Takes feedback for the overall panel. Not for just a specific category.
***

### **5. Type of Associate**
**Bad Technical Skills** - Below average technical skills.<br />
**Bad Soft Skills** - Below average soft skills.<br />
**Good Technical Skills** - At or above average technical skills.<br />
**Good Soft Skills** - At of above average soft skills.
***

### **6. Recording Type**
**Audio** - Audio was used to record this panel. <br />
**Video** - Video was used to record this panel.
***

### **7. Recording Consent**
**Yes** - I had consent to record this panel. <br />
**No** - I did not have consent to record this panel.
***

### **8. Interview Date**
The date of the interview. This data comes from another component. InterviewInitial date field.
***

### **9. Interview Time**
The start time of the interview. This data comes from another component. Interview Initial start button. 
***

### **10. Interview Duration**
The duration of the interview. This data comes from another component. Time starts when panelist clicks start on interview initial. Time continues until panelist clicks check mark on interview main. This duration needs to be sent to this component to display here.
***

### **11. Interview Mode**
**Google Meet** - This panel was conducted using Google Meet. <br />
**CISCO Webex** - This panel was conducted using CISCO Webex.
***

### **12. Internet Connectivity**
**Excellent** - Internet connection was perfect with no lag or interference at all. <br />
**Good** - Internet connection was almost perfect with minimal lag or interference.  <br />
**Fair** - Internet connection was okay with moderate lag or interference. The lag or interference did not affect the accuracy or goal of panel. <br />
**Poor** - Internet connection had lag or interference that made conducting panel difficult. It was hard to work with. <br />
**Bad** - Internet connection was unstable and panel could not be conducted. Panel was conducted by phone. 
***

### **13. Recording Link URL**
This is where the external panel recording link will go. Each panel will be recorded and saved externally. the URL to the recording should be entered here. 
***

### **14. Panel History**
This area shows panels related the current person being paneled. Relevant information is displayed in the table. It would be nice if there were hyperlinks that opened a new tab to the panel if necessary. This table is based on this trailhead example: [Display records on lightning component](https://trailhead.salesforce.com/en/content/learn/projects/slds-lightning-components-workshop/slds-lc-4).
This will show blank lines when the fields have no values stored in them. 
***

### **15. IMPORTANT NOTES**
Component
This component takes input and displays input from another component. All the input gathered from this component is saved to aura attributes listed at the top of the PanelViewTrackMisc.cmp file. The events are registered under the attributes where the comment says   <!-- Events -->. Handlers are under the  <!-- Handlers --> comment.

<br />

JSController
The init function runs on initialization of the component. c.fetchAssessments calls the Apex Controller method in PanelViewTrackMiscController. This method queries for assessments related to the current contact.
The JS controller also includes the logic for the pass and fail buttons.  

<br />

After the buttons is a function named handleAssessment. This function handles the assessment that is being passed to us from another component. The component passing this assessment to us, passes it as a PH_Assessment__c object so we save it as a PH_Assessment__c object in our attributes.

<br />

The updateAssessment function uses the PH_Assessment__c that we received from the other component and assigns all our data to its fields. We are assigning each custom field on the custom object PH_Assessment__c a value from our saved attributes by using cmp.get. After our assessment object is created and updated we send it to the PanelViewMain component to be saved since this component has the save button. To send this object to the PanelViewMain component we need to use an event. For this we use the updateAssessmentEvent and set its parameters to our object. Then fire the event. Now our event passes the PH_Assessment__c to the PanelViewMain component to be saved. 

<br />

**The files need to work on this component include:** <br />
PanelViewTrackMisc.cmp <br />
PanelViewTrackMiscController.js <br />
PanelViewTrackMisc.css <br />
PanelViewTrackMiscEvent.evt <br />
PanelViewTrackMiscController.cls <br />
PanelViewTrackMiscControllerTest.cls