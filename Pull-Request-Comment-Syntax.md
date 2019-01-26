## Q&A
### What filehosting services are supported?
Only GitHub is supported for now.

### What kind of pull requests are supported?
Only open pull requests will be scanned for comments.

### What kind of comments are supported?
Comments pointing to a changed file are supported. It is important to place the comment at the specific line where you want the refactoring to be performed. You want to rename a method? Place the comment at the line where the method is declarated.

## What refactoring operations are supported?

Refactoring operations marked as WIP might not work properly at the moment.

### Adding override annotation to a method declaration
**BOT-Command:** ADD ANNOTATION Override

### Reordering modifiers of a field declaration inside a file correctly
**BOT-Command:** BOT REORDER MODIFIER

### Rename method
**BOT-Command:** BOT RENAME METHOD TO y

y needs to be replaced by the new name of the method.

### Remove method parameter
**BOT-Command:** BOT REMOVE PARAMETER y

y needs to be replaced by the parameter name of the parameter that should be deleted.