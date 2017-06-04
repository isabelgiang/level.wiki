All requirements marked as **Stretch** are not mandatory for release.

## General Requirements
* Version 1.0 of Level will support the Fighter class. `complete`
* Version 1.1 of Level will support the Fighter, Bard and Druid classes `complete`
* **Stretch** - Level will support all 20 Dungeons & Dragons 5th edition classes.

## [Homepage](https://github.com/I461-Bridge/Level/wiki/Design-Specification#homepage) `COMPLETE`
* The homepage must display the text "Level" in the top center of the homepage. `complete` 
* The homepage must display the text "Updating D&D 5e Characters Made Easy" below the text "Level" at the top center of the page. `complete` 
* The homepage must have two dropdown menus which represent the interaction through which users can select classes and select levels.  `complete`
* The homepage's "Go button" must change the displayed page to the next page of the application (Step 1 of the level-up process for the given class and level) upon being clicked. `complete`

### [Class Selection](https://github.com/I461-Bridge/Level/wiki/Design-Specification#class-and-level-selection) 
* Users must be able to find and select the class for their search query in the drop-down menu for class selection. `complete`
* The drop-down menu for class selection must display the selected class in its text. `complete`
* Users must be able to change their class selection to another class. `complete`
* Users must be able to click anywhere on the input form in order to be able to provide input. `complete`
* Available classes must be sorted in increasing alphabetical order in the drop-down menu for class selection. (i.e, Bard, Druid, Fighter) `incomplete :(`
* The dropdown menu for class selection must be placed in the mid-center of the page above the dropdown menu for level selection. `complete`
* User must be able to click anywhere on the dropdown menu in order to open the dropdown menu and select a class. `complete`
* As a default state when initially opening the Level application, the text "Select Class" will be displayed in the dropdown menu's text as a placeholder. `complete` 


### [Level Selection](https://github.com/I461-Bridge/Level/wiki/Design-Specification#class-and-level-selection) `COMPLETE`
* Users must be able to find and select a level from 1 - 20 for their search query in the drop-down menu for levels. `complete`
* The drop-down menu for class selection must display the selected level in its text. `complete`
* Users must be able to change their level selection to another level. `complete`
* Available levels must be sorted in ascending order in the drop-down menu for levels. (i.e, 1, 2, 3, 4, 5, ... 20) `complete`
* The dropdown menu for level selection must be placed in the mid-center of the page below the dropdown menu for class selection. `complete`
* User must be able to click anywhere on the dropdown menu in order to open the dropdown menu and select a level. `complete`
* As a default state when initially opening the Level application, the text "Select Level" will be displayed in the dropdown menu's text as a placeholder. `complete`

### Go Button `COMPLETE`
* Users must only be able to navigate to the a new page if a class and level has been selected in the drop-down menu (if there is a class and level displayed in the text of dropdown menu). `complete`
* The homepage's "Go button" must be placed below the two dropdown menus in the bottom center of the page. `complete`
* The homepage's "Go button" should be disabled if both a class and level have not been selected. `complete`

## [Reference Collapsible Description](https://github.com/I461-Bridge/Level/wiki/Design-Specification#reference-pop-up-window) `COMPLETE`
* The window must open when the user clicks text that is colored green on any "Step" page in the Level application. `complete`
* The only text that will be colored green are spell names and Feature names. `complete`
* The window must display a description based on the text that is clicked on that is a definition about that text which corresponds with definitions provided by the Dungeons & Dragons 5th Edition handbook for that text. (i.e, green text is "Invisibility", displayed description is "A creature you touch becomes invisible until the spell ends. Anything the target is wearing or carrying is invisible as long as it is on the target’s person. The spell ends for a target that attacks or casts a spell.") `complete`



## [Steps Overview](https://github.com/I461-Bridge/Level/wiki/Design-Specification#step-1) 

### Organization `COMPLETE`
* Steps must follow a predefined ordering as follows: [Increase Hit Points](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#increase-hit-points), Increase [Proficiency](https://github.com/I461-Bridge/Level/wiki/Requirement-Specification#proficiency) (every four levels, with the proficiency bonus increasing by one each time it is displayed), Choose Features, Increase Spell Slots (for classes that use spells), Add Spells (for classes that use spells), Add Cantrips (for applicable classes - not generalized by DnD) `complete`
* If a Step is not applicable for the class in question, it must not be displayed in the Step level-up ordering (i.e, class, like Fighter, is not a spell user, so Increase Spell Slots and Add Spells and Add Cantrips should not be displayed) `complete`

### General Design `COMPLETE`
 * [Subheaders](https://github.com/I461-Bridge/Level/wiki/Design-Specification#subheaders)
   * The user's class and level that were selected at the homepage must be displayed at the top right corner of each Step page. (i.e, "Bard, Level 1") `complete`
   * The page must display the text "Step" along with the number of the Step which indicates its placement in the Step ordering at the top right of the page, below the displayed class and level. (i.e, "Step 1") `complete`
   * The corresponding Step title for the Step in question must be displayed below the text "Step" and the Step number in the top right. (i.e, "Increase Hit Points")  `complete`
 * [Next and Back Buttons](https://github.com/I461-Bridge/Level/wiki/Design-Specification#next-and-back-button) `COMPLETE`
   * There must be a next button at the bottom right section of the page `complete`
   * Upon clicking the next button, users must be taken to the next step, unless this step is the last (Step 1 to Step 2 / last step to Completed Page) `complete`
   * There must be a back button at the bottom left section of the page `complete`
   * Upon clicking the back button, users must be taken to the previous step, unless this step is the first (Step 4 to Step 3 / Step 1 to Homepage) `complete`
 * **Stretch** - [Progress Bar](https://github.com/I461-Bridge/Level/wiki/Design-Specification#progress-bar)
   * There must be a progress bar at the bottom of the page, filled to A/B, where A is the current step number, and B is the calculated number of steps this process includes for this specific Class and Level.

## Step-Specific Requirements

### [Increase Hit Points](https://github.com/I461-Bridge/Level/wiki/Design-Specification#increase-hit-points)
 * The page must display text that represent instructions on how to calculate Hit Points using a Hit Die and the constitution modifier (i.e, Fighter, Step 1: roll a 1d10, then add your character’s constitution modifier) `complete`
 * The page must display instructions that correspond with the appropriate Hit Point instructions the class and level that the user selected, and no other class. `complete`
 * The page must display an image of the correct dice type for their character class.
   (Fighter: illustration of a 10-sided dice) `incomplete :'(`

### [Proficiency](https://github.com/I461-Bridge/Level/wiki/Design-Specification#figure-5) `COMPLETE`
 * The page must display instructions directing the user to change their proficiency to +3 at Level 5, +4 at Level 9, +5 at Level 13, and +6 at Level 17 (cumulatively increasing the added proficiency bonus by 1 for every four levels). `complete`
 * The Proficiency Step page must not display for at levels that are not Level 5, Level 9, Level 13 and Level 17. `complete`

### Features `COMPLETE`
 * The content of each Feature should be displayed on its own page. `complete`
 * The application must only load Steps that display features for the user's selected Level & Class, and the features for no other Levels and/or Classes. `complete`
 * If a Feature involves displaying a list, each choice available must be expandable using the Reference Collapsible Description. `complete`
 * **Stretch** - If a Feature involves displaying a list, each choice must be sorted in alphabetical order. 

### Increase Spell Slots `COMPLETE`
 * The page must display the total number of spells slots gained (in other words, the total number of spell slots that the user should have overall) `complete`
 * The page must display the total amount for each spell slot currently gained. `complete`
 * **Stretch** - The page must display the change in spell slots from the previous level. 
 * **Stretch** - Add description of spell slots so users can understand what spell slots are

### Add Spells `COMPLETE`

 * The page must only display the spells that correspond with the spell slots available for the user's class and level (i.e, User has Level 6 Spell Slots, only spells up to Level 6 are displayed) `complete`
 * If, for the user's chosen Level and Class, a Feature for replacing one of their previous spells is available, there must be text displayed on the page instructing the user to do so. (i.e, "If desired, exchange one of your old spells for a new spell.") `complete`
 * Spells are categorized by spell level and are displayed under corresponding spell level categories. (i.e, Spell Level 3 Spells: <spell 1>, <spell 2>, <spell 3>) `complete`
 * **Stretch** - Clicking on a spell name will display detailed effects, properties, constraints displayed in the Reference Collapsible Description; all relevant and correct information as specified in the Handbook (also verifiable with Roll20)

 ### Add Cantrips `COMPLETE`

 * The page must only display cantrips that correspond with the user's chosen level and class `complete`
 * Cantrips are categorized based on character level and should be displayed under corresponding character level categories (i.e, Character Level 3: <cantrip 1>, <cantrip 2>, <cantrip 3>) `complete`
 * This page must only be displayed when a character gained a new cantrip, as specified by the Dungeons & Dragons handbook. `complete`
  * **Stretch** - Clicking on a cantrip name will display detailed effects, properties, constraints displayed in the Reference Collapsible Description; all relevant and correct information as specified in the Handbook (also verifiable with Roll20)

## [Completed Page](https://github.com/I461-Bridge/Level/wiki/Design-Specification#end) `COMPLETE`
* The page must display the text "Congratulations! You are now a Level {level} {class}!" with {class} representing the class that the user selected and {level} representing the level that the user selected. (i.e, “Congratulations! You are now a Level 5 Wizard”) `complete`
* When the back button is clicked, the user must be able to return to the previous page, which should be the last Step in the level-up process for that specific class-level configuration. `complete`
* When the "Level Up Again" button is clicked, the application must change from the current page to the home page, and the application must be returned to its default state. `complete`