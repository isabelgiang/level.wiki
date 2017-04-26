# Architecture Specification


## IntroOutroHandler

A handler which manages start screen and end screen user interaction and interface behavior for the Level application. 
Creates and updates Level's user interface for start and end behavior.
Receives and manages all user input, connecting this input to other components such as `LevelRecipe` and `RecipeBox`.


### Properties
| Name | Type | Description |
| --- | --- | --- |
| userClass | `string` | The Dungeons & Dragons class, stored from user input. |
| userLevel | `number` | The Dungeons & Dragons level, stored from user input. |

### Functionality 
| Name | Parameters | Return | Behavior |
| --- | --- | --- | --- |
| displayDefault() | None | None | Renders webpage title "Level" in the top center of the screen. Renders webpage slogan "Updating D&D 5e Characters Made Easy" centered below the title. |
| displayChoices() | None | None | Retrieves list of available classes from `RecipeBox` and builds a dropdown menu from this list to display possible class choices. Builds a dropdown menu with corresponding choices for `number`s  ranging from 1-20 to display possible level choices |
| levelUpStart() | None | None | If chosen `userClass` is contained in `RecipeBox.classList` and `userLevel` is a `number` from 1-20, retrieves a `LevelRecipe` from `RecipeBox` with the class and level that matches `userClass` and `userLevel`. Begins the level-up process when user clicks on "Let's Begin" button. Calls `endBehavior()` when the level up process is complete. |
| endBehavior() | None | None | Creates and displays the end-screen interface. Renders a congratulations message with chosen `userClass` and `userLevel`.  (i.e, "Congratulations! You are now a Level 3 Bard.") Creates "Level Again" button. 
| resetUI() | None | None | When user clicks on "Level Again" button, returns interface to default state.

### Pre/Post
| Inputs | Outputs |
| --- | --- |


## RecipeBox

Manages the ...
Stores 

### Properties
| Name | Type | Description |
| --- | --- | --- |
| classList | `Array<string>`| A list of Dungeons & Dragons 5e classes. Represents the appropriate user input for classes. |
| recipeList | `Array<LevelRecipe>` | A list of `LevelRecipe`, with a corresponding recipe for each supported class and level combination.

### Functionality 
| Name | Parameters | Return | Description |
| --- | --- | --- | --- |
| getClassList() | None| `Array<string>` | Returns an `Array<string>` of Dungeons & Dragons 5e classes. | 
| getRecipe() | `string`, `number` | `LevelRecipe` | Returns a `LevelRecipe` that corresponds to the given `string` class and `number` level. | 



## LevelRecipe

Manages the ...
Stores the ... 

### Properties
| Name | Type | Description |
| --- | --- | --- |
| recipeClass | `string` | The Dungeons & Dragons class. |
| recipeLevel | `number` | The Dungeons & Dragons level. |
| done | `boolean` | True if `methodName` is complete. Otherwise, set to false as default. |
| hitPointInstruction | `string` | Represents the hit point modifier. Varies depending on class. (i.e, For Bards, "1d8 + Constitution Modifier") |
| stepList | `Array<StepDescription>` | A list that stores the appropriate `StepDescriptions` for `LevelRecipe' particular class and level. Ordered by Dungeons & Dragons rule specifications. |

### Functionality 
| Name | Parameters | Return | Description |
| --- | --- | --- | --- |
| isDone() | none | `boolean` | Returns true if . Otherwise, returns false. | 
| 


## StepDescription

### Properties
| Name | Type | Description |
| --- | --- | --- |
| userClass | `string` | The Dungeons & Dragons class. |
| userLevel | `number` | The Dungeons & Dragons level. |
| done | `boolean` | If false, `endBehavior` is called. |

### Functionality 
| Name | Parameters | Return | Behavior |
| --- | --- | --- | --- |
| Takes the user's current location and gets their current location's city and state. | User's current location's city and state are inputted into the search bar when this button is clicked. |

### Pre/Post
| Inputs | Outputs |
| --- | --- |
| Event handler: `onClick` | Replaces the content of the search bar with the user's current location's city and state. |


## SpellManager

### Properties
| Name | Type | Description |
| --- | --- | --- |
| spellSlots | `string` | The Dungeons & Dragons class. |
| spellNames | `number` | The Dungeons & Dragons level. |

### Functionality 
| Name | Parameters | Return | Behavior
| --- | --- |
| Takes the user's current location and gets their current location's city and state. | kUser's current location's city and state are inputted into the search bar when this button is clicked. 

### Pre/Post
| Inputs | Outputs |
| --- | --- |
| Event handler: `onClick` | Replaces the content of the search bar with the user's current location's city and state. |

## StepBuilder

### Properties
| Name | Type | Description |
| --- | --- | --- |
| userClass | `string` | The Dungeons & Dragons class. |
| userLevel | `number` | The Dungeons & Dragons level. |
| done | `boolean` | If false, `endBehavior` is called. |

### Functionality 
| Name | Parameters | Return | Behavior |
| --- | --- |
| Takes the user's current location and gets their current location's city and state. | kUser's current location's city and state are inputted into the search bar when this button is clicked. 

### Pre/Post
| Inputs | Outputs |
| --- | --- |
| Event handler: `onClick` | Replaces the content of the search bar with the user's current location's city and state. |

## PopUpBuilder

### Properties
| Name | Type | Description |
| --- | --- | --- |
| userClass | `string` | The Dungeons & Dragons class. Defaults  |
| userLevel | `number` | The Dungeons & Dragons level. Defaults |
| done | `boolean` | If true, `endBehavior` is called. Defaults as false. |

### Functionality 
| Name | Parameters | Return | Behavior
| --- | --- | --- | --- |
| getAvailableClasses() | None | `Array<string>` | Retrieves an `Array<string>` of Dungeons & Dragons classes which represent appropriate user input. | 

### Pre/Post
| Input | Output |

## ClippyInfo

### Properties
| Name | Type | Description |
| --- | --- | --- |
| userClass | `string` | The Dungeons & Dragons class. |
| userLevel | `number` | The Dungeons & Dragons level. |
| done | `boolean` | If false, `endBehavior` is called. |

### Functionality 
| Name | Parameters | Return | Behavior |
| --- | --- |
| Takes the user's current location and gets their current location's city and state. | kUser's current location's city and state are inputted into the search bar when this button is clicked. 

### Pre/Post
| Inputs | Outputs |
| --- | --- |
| Event handler: `onClick` | Replaces the content of the search bar with the user's current location's city and state. |