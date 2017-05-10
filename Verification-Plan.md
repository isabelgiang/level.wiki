# Overview

This document details the tests that will be performed in order to verify that the behavior of our application works to our determined requirements. 
## General Process
Verifications will be completed manually through human interaction with the application and its components, after each an implementation for each requirement has been attempted. 

Initial verification tests will be performed for the application's respective components by the person to which they are assigned. Other team members will be notified when this is complete through Facebook. 
Other team members will then verify the components by performing specified tests once the functionality for a component overall is determined to be finished by its owner and inform the team of the results of these tests by a weekly meeting (Monday or Friday). 


# [Homepage](https://github.com/I461-Bridge/Level/wiki/Design-Specification#homepage)
### [Class Selection](https://github.com/I461-Bridge/Level/wiki/Design-Specification#class-and-level-selection)
| Requirement | Verification |
| ----------- | ------------ |
| Users must be able to find and select the class for their search query in the drop-down menu for class selection, and have visual indication that this has been completed. | **1**. Click on the drop-down menu. <br> **2**. If a textbox expands from the drop-down menu and displays class names, click on the class "Barbarian". <br> **3**. Verify that the text displayed in the drop-down menu now shows "Barbarian". <br> **4**. Verify that the stored class name in `stepClass` in `stepDescription` is "Barbarian". <br> **5**. Repeat steps 1-4 for the classes "Druid" and "Bard." |
| Users must be able to deselect the class for their search query in the drop-down menu for class selection, and have visual indication that this has been completed. | **1**. Verify that the class "Barbarian" has been selected through the aforementioned process. <br> **2**. Click on the drop-down menu. <br> **3**. Click on the class "Barbarian". <br> **4**. Verify that there is no text displayed in the drop-down menu text box. <br> **5**. Verify that that the stored class name in `stepClass` in `stepDescription` is now null. <br> |
| Available classes must be sorted in increasing alphabetical order in the drop-down menu for class selection. | **1**. Click on the drop-down menu. <br> **2**. Verify that the classes are displayed in the textbox in the order: "Barbarian", "Bard", "Druid". <br> |
### [Level Selection](https://github.com/I461-Bridge/Level/wiki/Design-Specification#class-and-level-selection)
| Requirement | Verification |
| ----------- | ------------ |
| Users must be able to find and select a level from 1 - 20 for their search query in the drop-down menu for levels, and have visual indication that this has been completed. | **1**. Click on the drop-down menu. <br> **2**. Verify that the numbers 1-20 are displayed. **3.** Click on the number "1". <br> **4**. Verify that the text displayed in the drop-down menu now shows "1". <br> **5**. Verify that the stored level name in `stepLevel` in `stepDescription` is "1". <br> **6**. Repeat steps 1-4 for the levels 2, 7, and 20. |
| Users must be able to deselect the level for their search query in the drop-down menu for levels, and have visual indication that this has been completed. | **1**. Verify that the level "1" has been selected through the aforementioned process. <br> **2**. Click on the drop-down menu. <br> **3**. Click on the level "1". <br> **4**. Verify that there is no text displayed in the drop-down menu text box. <br> **5**. Verify that that the stored class name in `stepLevel` in `stepDescription` is now null. <br> |
| Levels must be sorted in ascending order in the drop-down menu for levels. |  **1**. Click on the drop-down menu. <br> **2**. Verify that the levels are displayed vertically in the textbox in the order: "1, 2, 3, 4, 5, 6, 7, 8, 9, 10, ... 20". <br> | 


### Search Start
| Requirement | Verification |
| ----------- | ------------ |
| Users must be able to begin the level-up process by clicking on the "Go" button. | **1**. Select the class "Barbarian" and verify that it has been selected correctly by the aforementioned process in "Class Selection". <br> **2**. Select the level "1" and verify that it has been selected correctly by the aforementioned process in "Level Selection."  <br> **3**. Verify that the "Go" button is present on the page below the drop-down menus. <br> **4**. Click on the "Go" button. **5**. Verify that the page that is displayed is [the page for Step 1](https://github.com/I461-Bridge/Level/wiki/Design-Specification#step-1). <br> **6**. Repeat steps 1-5 for the class "Druid" and the level "20". |
| Users must only be able to navigate to the a new page if both class and level have been selected | **1**. Select the class "Barbarian", but do not select a level. <br> **2**. Click the "Go" button. <br> **3**. Verify that the page has not changed from [the home page](https://github.com/I461-Bridge/Level/wiki/Design-Specification#homepage). <br> **4**. Repeat steps 1-3, except select level "1" and do not select a class. <br> **5**. Repeat steps 1-4, except select a different class, and a different level (ex: "Bard", "17"). |



# [Steps](https://github.com/I461-Bridge/Level/wiki/Design-Specification#step-1)

## Step Overview

### Organization

<table width="300">
  <tr>
    <td> This is some text </td>
    <td> This is some somewhat longer block of text </td>
    <td> <ul><li> Steps must be ordered as follows: <ul><li> [are links working anymore](www.google.com) [Simple Increases](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#simple-increases) </li><li> [Increase Hit Points](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#increase-hit-points)</li> <li> [ Increase [Proficiency](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#proficiency) (when applicable) </li> <li> [Class Specific](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#class-specific-increases) (when applicable [Barbarian, Monk, Rogue, Sorcerer]) </li></ul> <ul><li>[Features](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#features) <li> Action Features (when applicable) </li><li> Enhance Features (when applicable) </li><li> Shape Features (when applicable) </li><li> Update Features (when applicable) </li> </ul><ul><li> [Magic](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#magic) <li> Increase Spell Slots (when applicable) </li> <li> Learn Spells, Cantrips, Incantations (when applicable) </li> </ul>   </td>
  </tr>
</table>
| Requirement | Verification | 
| ----------- | ------------ |
 <ul><li> Steps must be ordered as follows: <ul><li> [Simple Increases](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#simple-increases) </li><li> [Increase Hit Points](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#increase-hit-points)</li> <li> [ Increase [Proficiency](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#proficiency) (when applicable) </li> <li> [Class Specific](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#class-specific-increases) (when applicable [Barbarian, Monk, Rogue, Sorcerer]) </li></ul> <ul><li>[Features](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#features) <li> Action Features (when applicable) </li><li> Enhance Features (when applicable) </li><li> Shape Features (when applicable) </li><li> Update Features (when applicable) </li> </ul><ul><li> [Magic](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#magic) <li> Increase Spell Slots (when applicable) </li> <li> Learn Spells, Cantrips, Incantations (when applicable) </li> </ul>  

     <tr> 1. Select the class "Barbarian" and the level "1" and iterate through the level-up process. <br> 2. Verify that each page is in the correct order listed above up to "Update Features", which is the last step for "Barbarian." <br> 3. Repeat steps 1-2, except for the class "Druid" and the level "20" and verify that each page is in the correct order up to "Learn Spells, Cantrips, Incantations" which is the last step in the level-up process for Druids. <br> </tr> 
</tr>

### General Design
| Requirement | Verification |
| ----------- | ------------ |
 * [Subheaders](https://github.com/I461-Bridge/Level/wiki/Design-Specification#subheaders)
   * On the top of each step page, users must be shown the Class and Level for which they are iterating through a level-up proces.
   * On the top of each step page, users must be shown which Step they are on, both number and title, and the purpose of the Step, in terms of what information it provides (Ex: Step 1, Increase Hit Points)
| Requirement | Verification |
| ----------- | ------------ |
 * [Next and Back Buttons](https://github.com/I461-Bridge/Level/wiki/Design-Specification#next-and-back-button)
   * There must be a next button at the bottom right section of the page
   * Upon clicking the next button, users must be taken to the next step, unless this step is the last (Step 1 to Step 2 / last step to Completed Page)
   * There must be a back button at the bottom left section of the page
   * Upon clicking the back button, users must be taken to the previous step, unless this step is the first (Step 4 to Step 3 / Step 1 to Homepage)
| Requirement | Verification |
| ----------- | ------------ |
 * [Progress Bar](https://github.com/I461-Bridge/Level/wiki/Design-Specification#progress-bar)
   * There must be a progress bar at the bottom of the page, filled to A/B, where A is the current step number, and B is the calculated number of steps this process includes for this specific Class and Level.

# Simple Increases 
| Requirement | Verification |
| ----------- | ------------ |
### [Increase Hit Points](https://github.com/I461-Bridge/Level/wiki/Design-Specification#increase-hit-points)
 * User's must be provided with correct, simple Hit Die instructions
 * (Fighter, Step 1: roll a 1d10, then add your character’s constitution modifier)
 * Users must be see a visual representation of the correct dice type for their character class 
   (Fighter: illustration of a 10-sided dice)
| Requirement | Verification |
| ----------- | ------------ |
### [Proficiency](https://github.com/I461-Bridge/Level/wiki/Design-Specification#figure-5)
 * Users must be provided with a Step that instructs them to increase their proficiency to +3 at Level 5, +4 at Level 9, +5 at Level 13, and +6 at Level 17

# Features
| Requirement | Verification |
| ----------- | ------------ |
| Users must be provided with all the features for their Level & Class, and the features for no other Levels and/or Classes. | 1. Select "Barbarian" for the class, level "1" for the level and iterate through the level-up process to Step 3. <br> 2. Open the DnD 5e API, query `barbarian-features` and verify that the displayed text is the same as the JSON text stored in the API. <br> 3. Go to the [Roll 20 page for Barbarian](https://roll20.net/compendium/dnd5e/Classes:Fighter#content) and verify that the features stored are correct. <br> 4. Repeat steps 1-3 for the class "Druid" and the class "Bard", querying the API with `{class-name}-features`, and for different levels of "Barbarian". |
* Users must be provided with Steps that provide instructions on how to add new or adjust old features for their character, as specified by the rules for each specific Class and Level.
* For updating existing Features, users must be shown the correct information for the given level and class. (Change Song of Rest from 1d6 at Level 2 to 1d8 at Level 9)
### Organization
 * Each Feature must have its own Step.
 * If a Feature has functions that are separate (in the sense that their functionality is not related to each other), this separation will be visually indicated by breaking up the container that hods the feature into multiple Steps.
### Formatting 
 * If a Feature includes displaying a list, each choice must be shown as a bullet point to avoid implying to the user that they must indicate their choices on Level's interface
 * If Feature choices are long (too many and/or too lengthy to fit comfortably on a mobile web page), choices must be labeled, included description must be removed entirely, then be expandable in a Reference Pop-Up Window for full detail.


# Magic
| Requirement | Verification |
| ----------- | ------------ |
 * If a character is gaining magic, or spellcasting, there must be a prominent region which shows their Spell Save Difficulty Class and their Spell Attack Modifier, with lots of Jargon Keywords
 * Users must be informed as to which spell slots they have just gained, and have the ability to see what their total spell slots are.
 * User's must be informed as to how many spells they are able to learn
 * If the user’s character has the feature to replace existing spell, they must be prompted that they have that option.
 * All possible spells must be shown, for their class and level (only from the Player’s Handbook)
 * Spells must be expandable to show detailed effect, properties, constraints; all relevant and correct information as specified in the Handbook
 * Once expanded to the Spell page, users must be able to return to the previous Step page with a back button.
### Organization
 * Spells must be sorted by their spell level
 * Under spell level, spells must be in alphabetical order



# [Completed Page](https://github.com/I461-Bridge/Level/wiki/Design-Specification#end)
| Requirement | Verification |
| ----------- | ------------ |
| Users must be given a visual indication that level-up is complete, with a message that contains the user's name and class. (“Congratulations! You are now a Level 5 Wizard”) | **1**. Iterate through the level-up process for the class "Barbarian" and the level "1". <br> **2**. Verify that the text displayed on the screen is "Congratulations! You are now a Level 1 Barbarian!" |
| Users must be able to return to the previous Step page with a back button | **1**. Iterate through the level-up process for the class "Barbarian" and the level "1". <br> **2**. Verify that the screen displayed is the "Update Features" step, which should be the last Step for Barbarian. <br> **3**. Repeat steps 1-2 for the class "Druid" and the level "20", except verify that the last step is "Learn Spells, Cantrips, Incantations", which should be the last Step for Druid. |
| Users must be able to iterate through the Level process again if desired, by clicking on the "Level Up" button which should bring them back to the homepage. | **1**. Verify that the "Level Up" button is located below the displayed "Congratulations!" message. <br> **2**. Click on the "Level Up" button. <br> **3**. Verify that the application changed pages to the original home page with its default state (blank fields for "class" and "level"). |
