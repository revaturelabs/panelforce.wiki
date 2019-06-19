**# Welcome to the panelforce wiki!**

Data model will be presented on Friday.

**## Data Model** (so far):
**Objects**
1. Training
2. Training Track
3. Track Categories
4. Train
5. Train Assign
6. Training Assignment
7. Contact
8. Assessment
9. Assessment Line Item
10. Record Type = Panel
11. Name objects PH__ implies 'place holder' until data model is in.

MISC
1. One User (Interviewer).
2. Average number of panels associates have to take to pass.
3. Names: Panel Builder, Panel Interview.
4. History of panels with the latest panel on top.
5. Code freeze 6/24.

***

**## Standup Notes:**
To-date
* Two meetings with Project manager laying out specifications and requirements.
* Eugene is Team Lead.
* Wire Frame presentations and vote.
* Discord channel created.
* Use cases presented.

Note: decisions on design: Contact page, Track page, Assessment page, Interview page.

Analysis of requirements.
* Pass / Fail Panel.
* Proficient in communication (check box)
* Proficient in technology (check box)
* Fail one still has a chance to pass.  Still no official data model but dev data model
in place.  Expecting actual development to begin currently.
* **Renaming of four main windows.**
* Basic design of each window including buttons and flow logic.


We have 9 **components**.
Every person develops one component.  There will be no issues integrating.
Eugene (Team Lead) believes all development can be done in two days.  We 
spent three days on planning.

Add-ons like 'Time-stamp' (not recording time) should be doable.


6/19

all was supposed to be done.
* Eugene wants to know what's new
* Parth: finished handler and a helper method.  Needs to make sure the right categories are called.  That was his challenge.
* James: able to switch between categories.  Needs to integrate with other components. 80% done.
* Dwayne: challenge was categories.  Needs to add ability to see score and # of categories. 80% done.
* Cody: 90% done.  Implemented Apex class and populates a component with Track as well as candidate.  Will finish today.  Challenge was getting his SOQL to work.
* Caleb: Did research on how to JavaScript with different elements on page.  GetElement by Id. component.find.  He can finish in a couple of hours.  60-70% done.
* Josh: done with autopopulation.  Was able to filter categories.  Did buttons for pass/fail.  Needs to swap labels to editable.  Needs to test event.  Doing onChange functionality within search.
* Eli: Needs help populating Track name and dereferencing Contact Id.
* Glory: created an object called timestamp.  There he stores the time stamp.  Got help from Cody to connect Apex to JavaScript.  Still has logic to implement.  Needs to finish connecting JavaScript to Salesforce.  Needs milliseconds in Salesforce.  Still needs pause and other buttons.
* Eugene: almost everyone got help.  If you need help tell Eugene.  Wants to combine elements together.  Thinks that finished percentages are overestimated.  He thinks functionality is really close to 40% done.  Thinks all will be done by tomorrow.  Wants to know when we'll get the data model.  
* Harvey says we have till Monday. 
* Quinn is finished with his batch.  Catching up.  Was told data model coming soon.  Using SLDS should be enough but more styling requirements may come.  App will be used internally only.  Testing will start Thursday.