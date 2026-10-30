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