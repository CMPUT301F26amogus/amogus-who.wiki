# October 22 Team Meeting

10 parts
1. Codebase - exist(?)
2. Make sure front and back end connect to each other (MVC style)
3. TA needs to see that there is reasonable progress every week
4. Whenever we write code or use ai agents, make sure to properly cite it
> > We’ll get a document about how to cite from the TA
5. Need to add comments to code base
6. Documentation
>'Important'
> > Once you start implementation your planning documents updates as things change
7. Test cases
> Each user story have their own definition of “done”
> Test cases for each user story, label the User Story that each test case belongs to
8. **Make a uml**
9. Backlog usage and/or updates as tasks are completed
10. Remember to change ui and storyboard as changes are made

### Wiki page, Meeting Notes
- Add points/ ‘recordings’ of team meetings to the wiki
- Review sprint progress
- Meetings notes for sprint
> - “What should we finish by next sprint?”
> - “Did we finish what we set out to do the previous sprint?”
> - “What can we change about how we did to improve progress”

**make sure everyone is contributing to the project equally**

Final demo - in December
To be continued…

**All Ui pages need to be labeled in the wiki and have desc.**

We’ll get overall feedback for part 2 deliverables
> Hard deadline for next Tuesday (27 Oct.)
> Monday or Sunday if possible (26 or 25 Oct.)


***

# October 27 Team Meeting

Attendees:

- Cash, Huiyan, Layomi, Nathaniel, Adam

Tasks Discussed:

- Division into View and Model teams:
> View: Adam, Cash, Nathaniel (~10 views each)
> Model: Layomi, Huiyan, Avery, Mo
- Controllers and integration will be covered in the next meeting (next week)

Goals:

- All model services relevant to the first-half user stories is complete with unit tests
- All views are complete to a serviceable condition with unit tests
> Serviceable meaning all actions are accessible from the view, though the visuals may be lacking

***

# October 29 Team Meeting

### remember to add comments and documentation 
- documentation
``` 
      /**
      * 'short summary'
      * 
      * 'detailed description and/or uses'
      * 
      * '(if applicable) fail triggers and fail response'
      *
      * @param 'input variable name' 'description of the inputted variable'
      * @return 'description of what was returned'
      */ 
      fun className(inputVariableName: Type) {
         ... 
         return..
      }
```

### Whenever someone is missing from the meeting they must contact the TA.
- It is **important to attend team meetings** as **attendance effects the marks of the individual as well as the team**


### Each member has to contribute to some code
 - A member shouldn’t do nothing but non-coding chores


### For documentations
- It should be updated based on progress
   > - Crc cards
   > - Uml
   > - Etc
- ‘ the app doesn’t really need to exactly conform to the ui diagrams’
   > - However, ‘Once you finalize the UI in code, you then would update the diagrams with the ui rendered by the app’
- **Make sure to update the image of the figma file in the wiki whenever changes are made**


**All meetings should have meeting notes which are uploaded to the wiki**


### Why dev branch?
- To resolve merge conflicts without endangering main


## Citing our code and AI usage
- Ai usage
   > - Ai model, date prompted, the promt, reason why the model was prompted (should be very detailed), and which file it was used it (eg used int [mainfile.kt](http://mainfile.kt/) in this function at line: …)
   > - the more details the better
      - **DO NOT USE AI FOR DOCUMENTATION**
         **DO NOT USE FOR:**
         - UI mockups
         - Storyboard sequences
         - Product backlogs
         - CRC cards

## proposed workflow
1. go through user stories to decide skeleton functions needed to complete user stories
2. use skeletons to draw uml class diagrams
3. decide how classes relate to each other
4. implement uml diagrams in code
   - write tests as functions are implemented to asses function correctness
5. write tests for user stories to check if user story completion 

# Nov 3rd Team Meeting

Need to get backlog figured out; we decided to split the backlog into 2 parts.
### Views
Views are sorted by page, and each page is a Issue in the backlog.

This means that people who work on views, will need to drag the page they are working on to the in progress section, each view "Issue" contains the specific objectives that need to be completed for that page, so reference the description for that Issue.

### Models
Models consist of functions that get and set the data within the database, and returns it to the controller. 
Every task that needs to be completed for model will be stored in a *Sub-Issue* from the original user story.
You can find every sub-issue that relates to model in the project backlog, they are all under the "Model" label, or you can just click the Model view.

Every time someone wants to work on something in model, just move a model sub-issue into the "in progress" section of the backlog.
*As of November 3rd, not all model sub-issues have been fully written yet*

### Kdoc
Functions should follow the proposed documentation method in the last meeting. Avery set up a automated workflow for the documentation compiled with kdoc every push to dev. This can be found under the page "code documentation" in the wiki reference that for the project documentation when working. 

### Meeting times for the future
In order to make meetings more consistent so that everyone participates, we propose a mandatory weekly meeting time; remaining undecided as of this meeting, follow up is still needed.

Attendees of this meeting: Adam, Nathaniel, Avery, Huiyan

# Nov 5th Team Meeting (To be transcribed):
https://docs.google.com/document/d/1FFzQ10_AajcFNiQZ9K8MoYUcVM3sZbX_gnGq7XXQTa0/edit?tab=t.0


# November 17 Meeting Notes

## Attendance

- [x] ~~Nathaniel~~  
- [x] ~~Layomi~~  
- [x] ~~Huiyan~~  
- [x] ~~Avery~~  
- [x] ~~Adam~~  
- [x] ~~Cash~~  
- [x] ~~Mo~~

## Retrospective

| What we accomplished | Where we went wrong |
| :---- | :---- |
| • view visuals are done (halfway point)<br> • database established and accessible<br> • navigation done<br> • integration tests made<br> • device ID recognition | • lack of communication<br> • no idea what to expect from other members<br> • unaware of structural changes<br> • irregular meeting times<br> • lack of outlines<br> • UML started last minute<br> • not enough dev merges<br> • didn’t follow branch naming convention<br> • model-view cohesion<br> • missed internal deadlines |

## Reference

The spreadsheet in question: [are we locked in?\!](https://docs.google.com/spreadsheets/d/1SeCeZp9gN4vv3Oo_53L1oKW5QcQJ7pcQsiwD2CWOWv8/edit?usp=sharing)

## Deliverables

1. Addressing TA feedback  
2. Code Base   
3. Code Documentation  
4. Test Cases  
5. UML Diagram of Object Oriented Design  
6. Product Backlog  
7. UI Mockups and Storyboarding  
8. Sprint Planning and Reviews  
9. Demonstration  
10. Tool Use

## Addressing TA Feedback

| What we’ve done | What we could work on |
| :---- | :---- |
| • used a dev branch<br> • updated Figma and Wiki | • consistent documentation<br> • contact TA when absent<br> • citing AI use<br> • branch naming convention<br> • define completed user stories |

## Code Base

### Task Organization

Our current organization of our workload is divided between Model and View teams, to which we intended to implement controllers once both were done. This approach relies on a few things to work:

* clear communication between members of both teams  
* all members working at the same pace  
* finishing implementation earlier to provide testing time

People working on views are overly dependent on the people working on the model in this structure — a UI is useless when the backend isn’t complete. This fails when the model is not finished quickly enough.

To avoid this, maybe we should be more focused on finishing each user story since that’s what needs to be implemented anyway. Each person would be responsible for ensuring that each feature is implemented, across the Model, Views, and Controllers required. 

Other suggestions are welcome.

#### Proposed Workflow (from October 29 Meeting Notes)

1. **Write the skeleton functions required per user story**  
2. Base UML diagrams off of skeleton functions  
3. Decide how classes relate to each other  
4. Implement UML diagrams in code  
   a. Write tests as functions are implemented to assess function correctness  
5. Write appropriate tests for each user story 

### Other Comments

* Any discrepancies between CRC cards and our current Model implementation?

## Code Documentation

### KDoc Summary

```kotlin
      /**
      * 'short summary'
      * 
      * 'detailed description and/or uses'
      * 
      * '(if applicable) fail triggers and fail response'
      *
      * @param 'input variable name' 'description of the inputted variable'
      * @return 'description of what was returned'
      */ 
      class className(inputVariableName: Type) {
         ... 
         return..
      }
```

### AI Citation

```kotlin
/* The following function is from Microsoft, Copilot, "How do I write a merge sort
 * in JavaScript?", 2023-08-31
 */
```

## Test Cases

| What we have right now | What we need for Part 4 |
| :---- | :---- |
| • model test cases<br> • some integration tests (navigation) | • more controller test cases<br> • new test cases for new user stories |

## UML Diagram of OO Design

### Proposed Workflow (from October 29 Meeting Notes)

1. Write the skeleton functions required per user story  
2. **Base UML diagrams off of skeleton functions**  
3. Decide how classes relate to each other  
4. **Implement UML diagrams in code**  
   1. Write tests as functions are implemented to assess function correctness  
5. Write appropriate tests for each user story

This UML diagram was not complete before we started writing code. Before we write any more code for the final prototype we should ensure that this is thoroughly hashed out (as in we should finish as much of this as possible tonight).

## Product Backlog

We have three backlogs with the user stories, model tasks, and view tasks. They indicate that before the Part 3 deadline, our app had many individual parts implemented but did not ultimately meet the desired features we sought out for our half-way prototype. It’s hard to say if it accurately represents our progress.

| User Stories | Model | Views |
| :---- | :---- | :---- |
| None of the user stories had moved from Ready… | It seems the majority is Done, but some are still In Progress or In Review. | Most tasks are either In Review or In Progress. |

We’ll have to make sure that all the user stories have moved to Done. More to be discussed in the Tool Use section.

## UI Mockups and Storyboarding

We’ve done a pretty good job with our UI mockup and Storyboard, but is it complete? In my review of all the user stories, I found that there were some functions that did not have a clear implementation in our UI design. Refer to the spreadsheet provided at the beginning of this document. Remember to update this documentation as we develop our app further.

## Sprint Planning and Reviews

The quality of our code reviews at every lab session will depend on our actual progress. According to the criteria written on the website, this is what’s expected:

“Maintain a record of what user stories are planned for each weekly sprint at its start, including who is to work on them.”

Therefore, we plan out which user stories we each need to complete by the end of each week (Friday or Saturday). We only have two weeks now.

## Demonstration

We have to plan out how we are to demo our app. This will be presented in front of our professors for Part 3 and in front of the entire lab section for Part 4\. Each should be under five minutes.

\*Note, may not be entirely accurate

### Suggestions:

* bring actual phones  
* bring multiple devices, perhaps one per role to demonstrate  
* focus on showing the typical user flow, not miscellaneous features

## Tool Use

### Git Branches

One of the recommendations that the TA mentioned was our use of Git branches. Instead of organizing them and naming them by our names, it should be named after the feature we are working on. Merge and delete each branch as they’re implemented.

Perhaps we could use the following format:

```
category/specific-feature
```

Examples:

```
campsite/campsite-search-filter			// US 01.01.02
lottery/entrant-leaves-lottery-waitlist		// US 01.02.02
fix/campsite-search-filter				// US 01.01.02
```

### Backlog

This is a tool that’s supposed to represent who’s working on what and when. Consistent use of it ensures we know what our progress is without the need to DM anyone.

Make sure to assign yourself to whatever tasks you’re doing. If multiple people are assigned to a task, they should communicate and work together. Also **move your task to the appropriate status.**

* Backlog: not assigned/dropped  
* Ready: assigned but not WIP  
* In Progress: WIP  
* In Review: has a pull request  
* Done: merged into dev

# Nov 19 DEMO and meeting

## DEMO

### It didn't work...
   * The first screen crashes so the rest can't be accessed

### User Stories
   * "I get why it's divided like that, but..."
      * It's hard to know when something is done
      * Each User Story should be a parent task, while model, view, or controller features should've been sub tasks
   * OR
      * Only have User Stories as tasks
   * User Stories could have better completion conditions

### Don't divide work by MVC, but instead by User Story
   * Group yourselves in one to one pairs to finish user stories, rather than grouping by model and view roles
      > That way there is a closer connection / communication between model and view

### Meetings
   * Frequents meetings are good, but...
      * Have one big meeting every week
         > To come together to do merge conflict and resulting bug fixes
      * Rather than meeting frequently, instead merge frequently, so work is more readily available to connect

### **PROBLEM #1**
   * Code is there but it isn't connected!

### For Final Demo
   * Is gonna be a 5 minute presentation
      * Each member should contribute something!
      * "Each member should say something"
   * **Business presentation theme**
      * To argue your app's appeal as a product
      * To demonstrate the main appeal of the product

## User Story Questions
   * Admin can act an actual Campsite Owner or Entrant, adding campsites, and making reservations
      > US 03.11.01 As an admin, I should be able to be a campsite owner and/or entrant with my admin profile.
   * Entrants get a notification with a reservation **confirmation**
      > US 01.05.02 As an entrant, I want to receive reservation by notification or downloadable CSV.
   * Entrants get a notification confirming a **reservation** cancelation
      > US 01.07.02 As an entrant, I want to receive confirmation of my campsite cancellation by notification or downloadable CSV.

***

## Meeting

### _**"Big One"**_
   * **WRITE MORE SPECIFIC USER STORY TESTS**

### Backlog and Issues
   * Parent issues are User Stories themselves
   * ~~Sub issues are features / Conditions of Completion (CoC)~~
   * Features and _Conditions of Completion_ (CoC) should be written as a checklist in the description of the issue
      > So that it is all in one place and readable at a glance
   * ***When User Stories are picked up***
      * Go through and write ***_defined_ Conditions of Completion***
      * **TDD Test Driven Development:** write test cases matching the **CoC** before writing code

### UML Usage
   * Can write code before updating UML, ***However!***
      * ***UML should be updated frequently!!***
         * (Add features / classes as they are completed)
         * DO NOT wait until major deadlines to update!

### User Story Assignments
   * Refer to the spreadsheet