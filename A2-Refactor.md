For this assignment, we refactored sections of the existing codebase to enhance comprehension and readability of the functionalities present in the web app. Specfically, we relocated script files into designated directories to categorise them, created model classes to replace the existing storage variables and refactored all code smells we could identify and process.

## Refactoring Directories
We segregated our JavaScript files in the src directory into categorised directories from the initial bunch of unorganised JavaScript files located in a single directory. This refactoring was completed to ensure ease of comprehension and readability upon initial contact with the codebase and also allows ease of development by having the scripts sorted and having a standard software structure. The categorised directories we decided upon are:

- **constants**

This directory was added to facilitate and store the constants used throughout the scripts in a singular location for ease of access and modification.

- **helpers**

This directory was added to store all helper functions for ease of access.

- **schemas**

This directory was added to store all model schemas created from the existing variables storing information.

- **stores**

This directory was added to use the created schemas and implement model stores to act as individual instances.

- **views**

This directory was added to store the management functions of large visual components present in our web app.

- **tests**

This directory already existed and serves its purpose by storing test cases for helper functions.

- **main.js**

This is the only JavaScript file not stored in any sub-directories of the src directory. Every function created from the other scripts are called to this file and an asset JavaScript file is built.

## Refactoring variables to schemas and stores
Another key refactor we made was converting the overused variables with many fields into model schemas and then import these schemas into the model stores to act as instances which are then imported into the script's functions which requires them. This refactoring was completed for ease of access and readability when working with variables which stores the data resulting from user interactions. 

Isolating the application state from the UI logic helps to reduce coupling. Eventually, these data stores would be used to act as a container for the data retrieved from an external database to be populated on the web page. The schemas and stores we created were:

***Schemas***
- **`calendarCellSchema`**
- **`calendarSchema`**
- **`groupSchema`**

***Stores***
- **`CalendarStore`**
  - Stores both group and calendar data as they are interdependent

## Refactoring of code smells
The last key refactor we made was to erase the code smells present from the previous release iteration as well as any generated code smells from our development during assignment 2 which was not refactored during the development process. This refactoring was necessary to improve the quality of the codebase as well as increasing readability for the developers. These code smells were identified through the usage of the SonarCloud analysis and fixed with the help of the SonarLint extension used in the IDE. The most significant code smells fixed were:

- **"Refactor this function to reduce its Cognitive Complexity from 18 to the 15 allowed."**

This was the hardest one to refactor, since it was with the fundamental structure of the code, regarding nested loops. It affects the maintainability of the code, by adding unnecessary complexity to the code. It was able to be resolved by simplifying the for loops, adding appropriate variables, and removing some unnecessary conditions.

- **"'If' statement should not be the only statement in 'else' block"**

This was able to be fixed by removing the nested loop. Again, this adds unnecessary complexity to the code, affecting the maintainability of the code.

- **"Refactor this redundant 'await' on a non-promise."**

This was able to be fixed by removing the await statement. It affects maintainability of the code. 