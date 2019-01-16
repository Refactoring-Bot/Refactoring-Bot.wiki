## **How to update the bot grammar**

Using refactorings via pull request comments requires the user to write valid pull request comments that comply the bot grammar. If a new refactoring is created or the grammar needs some changes or fixes, the bot grammar needs to be updated. To update the grammar, a developer needs to follow these steps:

### **Step 1:**

Inside our project, open the 'BotOperations.g4' file. It is located under 'src/main/antlr4/botGrammar/BotOperations.g4'.

### **Step 2:**

After the 'BotOperations.g4' has been edited to the developers liking and saved, right click on the 'Refactoring-Bot'-Project and run it as "Maven generate-sources".

### **Step 3:**

If 'Step 2* was successful, Antlr will generate multiple files under 'target\generated-sources\antlr4'. Copy those files and overwrite the files from 'src\main\java\de\refactoringbot\grammar' with the new generated files.