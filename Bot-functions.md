## Core bot functions
The refactoring bot consists of 3 important functions. These 3 functions are "Configuring", "Refactoring" and "Statistics".

### Configuring

The refactoring bot allows his users to create, update, delete and read configurations. These configurations are used to perform refactorings.

+ [[Configurations workflow|Configurations-workflow]] (TODO)

### Refactoring

The refactoring bot allows his users to run refactorings with their configurations and refactor code according to found issues of analysis services (like SonarCloud) or with commands found in comments of pull requests on filehosting services like (GitHub).

+ [[Refactoring workflow|Refactoring-workflow]] (TODO)

### Statistics [WIP]

Every performed refactoring will be saved to a database. This information can be used to show bot statistics in the future.

+ [[Statistics workflow|Statistics-workflow]] (TODO)