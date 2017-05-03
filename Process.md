## Communication
### Communication Tools
| Tool | Main Purpose | Details |
| ---- | ------------ | ------- |
| Facebook | Primary/Logistics |  <ul><li>Primary mode for informal communication, meeting coordination, urgent messages and other asynchronous communication as it is easily, reliably and quickly accessible to all group members.</li><li>Tagging feature (i.e, [@Isabel Giang](https://www.facebook.com/isabel.giang)) will be utilized for discussing matters directly related to an individual's work or other communication that requires directly addressing an individual</li></ul> |
| Slack | Collaboration |<ul><li>Primarily utilized for working together during planned coordination remotely and resolving bug reports. Discussion will be delegated to the appropriate channel based on its level of complexity.</li><li>Discussion Organization: <ul><li>*#design* - For discussion of higher level concepts (i.e, revisions to included features or overall structure of application) and aesthetics</li> <li>*#engineering* - For discussion of implementation details, architecture design of application</li></li></ul> |
| Google Drive | Documentation | <ul><li>Will be utilized to document meeting agendas that summarize discussions, progress made and to-do lists for each formal meeting</li> <li>Will also help to avoid miscommunication as team members can quickly and easily catch up on past discussions if meetings are missed, or quickly remember ideas and decisions previously discussed.</li> |

### Resolving Communication Issues
#### Lack of Responsiveness
* In the event that team members are not being responsive, other team members will contact the. After these initial attempts are made, the team member in question is responsible for contacting team members to catch up on progress and discussion missed. 
#### Miscommunication
* Team members will refer to meeting agendas and past project documentation (i.e, architecture specification, design specification) for clarification
* In the event of disagreement, primary owners of components and subsets of the project will make an executive decision to resolve any issues
## Coordination and Planning
### Weekly Meetings
* Thursday Meetings
    * Time: Scheduled from 6 - 10 PM, 2 hours duration
    * Location: On campus - either in a study room (specific location based on availability; generally Odegaard)
    * Purpose: Thursday weekly meetings would allow all of us to receive updates from one another, getting feedback for everyone’s responsibilities, delegate tasks in a timely manner with realistic deadlines, and give us an opportunity to have open discussion of what we have currently completed. It is also an opportunity for us to assess whether we have met the previous week's goals and to determine steps to change our process if necessary.
* Monday Meetings 
    * Time: Scheduled from 6 - 10 PM (in special circumstances, depending on necessity)
    * Location: Online, through Google Hangout or Slack coordination
    * Purpose: Monday meetings would serves as a checkpoint for any assignment that is due for the week. It’s a quick sync meeting with everyone as an assurance that we are ready to complete our assignment. Monday meetings are optional and would be mutually agreed.
### Project Management
* Tasks are assigned on **Thursday mornings**:
    * By assigning tasks early in the week, we can ensure that there is enough time for project members to plan accordingly and get feedback and help from other project members if needed.
* Tasks, regardless of quality, must be finished by the following week:
    * This ensures that all group members will make progress on something, even if it is not perfect. 
* Members provide an update on their progress by Monday.
    * Provides opportunity for project manager to determine if any additional steps or changes need to be made in order to complete our necessary work for that week, and allows team members a delegated time to get help from other team members if necessary.
### GitHub
* Teammates must make their own branch
    * Personal branch is a good way for members to explore coding challenges that we have without the concern of “breaking” the program. It gives additional room for members to learn, find defects, and debug their own code/assigned components. 
* Must mutually agree among the team before pushing to master
    *  Master branch is and should be a sanctuary. Changes to the master branch should be viewed as final decisions and be given proper weight and consideration accordingly. 

## Component Ownership
Overall, components are grouped and delegated based on level of technical ability to reasonably handle implementation of specific components, and the interconnectedness of the components. 
For example, the behavior of `RecipeBox` and `LevelRecipes` necessitates heavy interaction and exchange of data between the two components, so it makes sense to implement them together. 
<table style="width:100%">
  <tr>
    <th>Category</th>
    <th>Owner</th>
    <th>Component</th>
    <th>Why?</th>
  </tr>
  <tr>
    <td rowspan="2">Recipe Construction <br/> and Storage</td>
    <td rowspan="2">Isabel Giang</td>
    <td>RecipeBox</td>
    <td rowspan="2"><ul><li>RecipeBox and LevelRecipes require less technical ability to implement and manage, which is better suited for Isabel's skillset and ability. </li></ul></td>
  </tr>
  <tr>
    <td>LevelRecipes</td>
  </tr>
  <tr>
    <td rowspan="3">System Management <br/> and  Structure</td>
    <td rowspan="3">Diana Griffing</td>
    <td>IntroOutroHandler</td>
    <td rowspan="3"><ul><li>Diana has the strongest familiarity with the structure of the application's architecture, which makes her better suited for these components which handle higher level management of other components</li><li>Diana has technical skills which make her better suited for implementing these components</li></ul></td>
  </tr>
  <tr>
    <td> StepDescription </td>
  </tr>
  <tr>
    <td>SpellManager</td>
  </tr>

  <tr>
    <td rowspan="3">Information Retrieval <br/> and Interface Formatting:</td>
    <td rowspan="3">Sopheak Neak</td>
    <td>StepBuilder</td>
    <td rowspan="3"><ul><li>Sopheak has the strongest familiarity with the JavaScript libraries that we will be using to construct our interfaces, which these components heavily manage.</li> <li>Sopheak has the best understanding of how to successfully create and manage JSON files for ClippysInfo</li></ul></td>
  </tr>
  <tr>
    <td>ClippysInfo</td>
  </tr>
  <tr>
    <td>PopUpBuilder</td>
  </tr>

</table>


## Release Schedule
Schedule is timed to complete before finals week of Spring 2017 in order to accommodate focus on other finals, and to give graduating students in the project time to focus on Capstone presentations and graduation. We want to aggressively approach this application, and make sure we have enough room for failures. We chose our release as the 26th to give us an extra week of cushion, which hopefully will not be necessary as it would encroach on other schedules of finals and graduation. We then worked our way back setting realistic steps so that we achieve a completed product on the 26th. Following these deadlines will be the practices that ensure our completion.

| Date | Goals | 
| --------- | ---- | 
| May 5th | Complete testable components for one Dungeons & Dragons class |
| May 12th | Complete application with behavior working to desired specifications <br/>for one Dungeons & Dragons class  |
| May 19th | Complete application with behavior working to desired specifications <br/>for all three Dungeons & Dragons classes |
| May 26th | Complete application with defect-free behavior <br/> for all three supported Dungeons & Dragons classes |
## Contingency Plans
During weekly Thursday meetings, we will assess our process and our level of progress, if our level of progress is not to the goals stated above, we will explicitly determine what needs to be finished in order to be caught up (i.e, a specific subset of code, a specific set of mockups, etc) and coordinate to create a plan that ensures this work is complete along with future tasks.

If this is a an issue that seems to result from a flaw in our process, we will reassess our current procedures and change them based on the specific areas where we have fallen behind and why. For example, if a team member is finding it difficult to complete their goals for a particular component, it may be because the work distribution and the level of fit in terms of skillset was poorly assessed. It may also be because we don't have sufficient avenues for team members to seek support with their implementation issues. Both scenarios illustrate ways in which our process could be clearly changed and reassessed.