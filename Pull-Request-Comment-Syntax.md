## Q&A
### What filehosting services are supported?
Only GitHub is supported for now.

### What kind of pull requests are supported?
Only open pull requests will be scanned for comments.

### What kind of comments are supported?
Comments pointing to a changed file are supported. It does not matter where inside the changed file (line of code) the comment is pointing to. This is because the comment position returned by the API does NOT correspond to the true position of the comment inside the changed file (GitHub).

## What refactoring operations are supported?

Refactoring operations marked as WIP might not work properly at the moment.

### Adding override annotation to a method declaration
**BOT-Command:** ADD ANNOTATION Override LINE x

x needs to be replaced by the line-number where the method is declarated. For now we only support the Override annotation.

### Reordering modifiers of a field declaration inside a file correctly
**BOT-Command:** BOT REORDER MODIFIER LINE x

x needs to be replaced by the line-number where the field with incorrectly ordered modifiers is located.

### Rename method [WIP]
**BOT-Command:** BOT RENAME METHOD LINE x TO y

x needs to be replaced by the line-number where the method is declarated (not called). y needs to be replaced by the new name of the method.

### Remove method parameter [WIP]
**BOT-Command:** BOT REMOVE PARAMETER LINE x NAME y

x needs to be replaced by the line-number where the method is declarated (not called). y needs to be replaced by the parameter name of the parameter that should be deleted.