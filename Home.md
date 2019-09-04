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
12. Timestamp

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

Official data model received from Client and distributed via GitHub.
The only change in the data model was the Time_Stamp__c object with field changes.

GitHub repository setup alongside SFDX Unlocked package.  GitHub repo contains all code and developers are
using master checkouts in their own branches so that all branches contain a complete set of code.