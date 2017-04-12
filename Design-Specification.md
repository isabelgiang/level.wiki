# Design Specification

## Problem:
For an experienced Dungeons & Dragons player, leveling up a character is easy, but for novice players, it can be a **confusing mess of information**. This process is outlined in The Dungeons & Dragons Player’s Handbook, which is large, heavy, and costs over $30 ([Amazon](https://www.amazon.com/Players-Handbook-Dungeons-Dragons-Wizards/dp/0786965606)). For what is actually meant to be a **simple process containing 2-4 specific steps**, each individual player must sift through hundreds of pages of new attributes for their character’s specific class, the new spells available, and the spell index in order to get the information necessary to complete those steps. Most groups, or campaigns, only have one of these books between the 4 to 7 people, so when everyone levels up, it is a **time inefficient** and **difficult-to-learn** activity. All in all, it can be very frustrating to new players, and inconvenient to the experienced.

While the Wizards of the Coast - the makers of Dungeons and Dragons - have made books that do a wonderful job of easing players into the game mechanics of Dungeons and Dragons and are particularly detailed with the process of leveling up, the information in these books are not an **accessible resource** to everyone due to the **cost** and the **size** of the books, which may be intimidating and inefficient to novice players.

Although there are apps that allow players to store character sheets and automate the leveling up process, these apps do not provide **sufficient information** to give insight into the choices, or help them with spell decisions, and these players often end up have to use the handbook. Furthermore, these apps require you to use their entire character sheet, they are **inflexible** for different play styles. Players are forced to copy over information that may already be tracked in other campaign management tools like Roll20 or on the standard paper character sheet. Copying over every datapoint just for the leveling systems on these apps that poorly automate the process is **not efficient**.

Through our design, we hope to automate the leveling up process for Dungeons & Dragons by providing a **simple**, **convenient** and **quick** way for all players to access the information to level up **without needing to use books**.  Additionally, our solution will have the **flexibility** to accommodate users who track their character on paper, other D&D apps, or digitally on [Roll20](https://roll20.net/) and be **learnable** enough for **novice** players to use easily without inconveniencing **veteran** players.



## Solution:
### Overview

Level is a web-based application that optimizes and guides users through the leveling-up process for Dungeons and Dragons by acting as an reference that internally stores all the necessary information for leveling up in one place, opposed to the conventional level-up process which requires cross-referencing multiple different resources and scanning through many different pages to find the relevant information. 
By being web-based with mobile compatibility, Level will be accessible to users who do not have reliable mobile phones.

### Homepage

This is the homepage, which users will see upon opening the application. Here, users can select the class of their character and the level to which they are attempting to progress. Making this choice here is important as the information needed for each level-up varies based on these two factors. 


![Homepage ](imgs/homepage.png)
###### Figure 1


### Step 1
![Step 1 Page](imgs/step1.png)
#### Reference Pop-Up Window
![Picture of reference window](imgs/hitpoints.png)
### Step 2
![Step 2 Page](imgs/step2.png)
### Step 3
![Step 3 Page](imgs/step3.png)
### End
![End Result Page](imgs/levelup.png)

Level gives a simple, easy step by step process to level up for both beginners and experts.

Beginners will love the simple walk through, with easy access to extra information and where to find all elements on the Character Sheet

Experts will enjoy not having to open their Player Handbook and find and flip between 3 or more pages at the same time.