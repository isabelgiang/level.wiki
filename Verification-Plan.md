# Overview

This document details the tests that will be performed in order to verify that the behavior of our application works to our determined requirements. 
## General Process
Verifications will be completed manually through human interaction with the application and its components, after each an implementation for each requirement has been attempted. 
Initial verification tests will be performed for the application's respective components by the person to which they are assigned. Other team members will be notified when this is complete through Facebook. 
Other team members will then verify the components by performing specified tests once the functionality for a component overall is determined to be finished by its owner. 


**When**: Verifications will be tested before each commit. Additionally, when a component is completely done, the person responsible should alert the team by sending a message on our *#general* channel on Slack, after which each team member will verify the requirements for that component. This system will ideally ensure that all requirements have been verified for a component.

# [Homepage](https://github.com/I461-Bridge/Level/wiki/Design-Specification#homepage)

* Users CAN NOT make accounts, and their data WILL NOT be recorded or stored
* All information provided to the users must be correct, or as correct as official sources: Roll20, D&D Player’s Handbook
* Users must be provided a clear and concise instructions for how to follow the prescribed leveling up process, which must be broken into the manageable elements already separated in the book (D&D Player’s Handbook 5th Edition)

### [Class Selection](https://github.com/I461-Bridge/Level/wiki/Design-Specification#class-and-level-selection)
* Users must be able to find and select the class for their search query  
* Users must be able to deselect the class for their search query
* Available classes must be sorted in increasing alphabetical order

### [Level Selection](https://github.com/I461-Bridge/Level/wiki/Design-Specification#class-and-level-selection)
* Users must be able to find and select the level for their search query 
* Users must be able to deselect the level for their search query
* Levels must be sorted in ascending order

### Search Start
* Users must be able to begin the level-up process in some way
* Users must only be able to navigate to the a new page if both class and level have been selected  


# [Steps](https://github.com/I461-Bridge/Level/wiki/Design-Specification#step-1)

## Step Overview

### Organization

* Steps must be ordered as follows:
  * [Simple Increases](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#simple-increases)
    * [Increase Hit Points](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#increase-hit-points)
    * Increase [Proficiency](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#proficiency) (when applicable)
    * [Class Specific](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#class-specific-increases) (when applicable [Barbarian, Monk, Rogue, Sorcerer])
  * [Features](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#features)
    * Action Features (when applicable)
    * Enhance Features (when applicable)
    * Shape Features (when applicable)
    * Update Features (when applicable)
  * [Magic](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#magic)
    * Increase Spell Slots (when applicable)
    * Learn Spells, Cantrips, Incantations (when applicable)

### General Design
 * [Subheaders](https://github.com/I461-Bridge/Level/wiki/Design-Specification#subheaders)
   * On the top of each step page, users must be shown the Class and Level for which they are iterating through a level-up proces.
   * On the top of each step page, users must be shown which Step they are on, both number and title, and the purpose of the Step, in terms of what information it provides (Ex: Step 1, Increase Hit Points)
 * [Next and Back Buttons](https://github.com/I461-Bridge/Level/wiki/Design-Specification#next-and-back-button)
   * There must be a next button at the bottom right section of the page
   * Upon clicking the next button, users must be taken to the next step, unless this step is the last (Step 1 to Step 2 / last step to Completed Page)
   * There must be a back button at the bottom left section of the page
   * Upon clicking the back button, users must be taken to the previous step, unless this step is the first (Step 4 to Step 3 / Step 1 to Homepage)
 * [Progress Bar](https://github.com/I461-Bridge/Level/wiki/Design-Specification#progress-bar)
   * There must be a progress bar at the bottom of the page, filled to A/B, where A is the current step number, and B is the calculated number of steps this process includes for this specific Class and Level.

# Simple Increases 

### [Increase Hit Points](https://github.com/I461-Bridge/Level/wiki/Design-Specification#increase-hit-points)
 * User's must be provided with correct, simple Hit Die instructions
 * (Fighter, Step 1: roll a 1d10, then add your character’s constitution modifier)
 * Users must be see a visual representation of the correct dice type for their character class 
   (Fighter: illustration of a 10-sided dice)

### [Proficiency](https://github.com/I461-Bridge/Level/wiki/Design-Specification#figure-5)
 * Users must be provided with a Step that instructs them to increase their proficiency to +3 at Level 5, +4 at Level 9, +5 at Level 13, and +6 at Level 17

### Class Specific Increases
 * Barbarians must be provided with a specific Step to increase Rage and/or Rage Damage at Levels specified by the rules
 * Monks must be provided with specific Steps to increase Martial Arts, Ki Points, and Unarmored Movement at Levels specified by the rules
 * Rogues must be provided with a specific Step to increase Sneak Attack at Levels specified by the rules
 * Sorcerers must be provided with a specific Step to increase Sorcery Points at Levels specified by the rules

# Features
* Users must be provided with all the features for their Level & Class, and the features for no other Levels and/or Classes.
* Users must be provided with Steps that provide instructions on how to add new or adjust old features for their character, as specified by the rules for each specific Class and Level.
* For updating existing Features, users must be shown the correct information for the given level and class. (Change Song of Rest from 1d6 at Level 2 to 1d8 at Level 9)
### Organization
 * Each Feature must have its own Step.
 * If a Feature has functions that are separate (in the sense that their functionality is not related to each other), this separation will be visually indicated by breaking up the container that hods the feature into multiple Steps.
### Formatting 
 * If a Feature includes displaying a list, each choice must be shown as a bullet point to avoid implying to the user that they must indicate their choices on Level's interface
 * If Feature choices are long (too many and/or too lengthy to fit comfortably on a mobile web page), choices must be labeled, included description must be removed entirely, then be expandable in a Reference Pop-Up Window for full detail.


# Magic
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
* Users must be given a visual indication that level-up is complete (“Congratulations! You are now a Level 5 Wizard”)
* Users must be able to return to the previous Step page with a back button
* Users must be able to iterate through the Level process again if desired, via a button on the bottom
