# Set up the bot as developer

## Prerequisites...

### ...to run the bot

1. [MySQL](https://www.mysql.com/de/products/community/) must be installed, configured and running.
2. [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) must be installed.
3. The commits and pull requests are created under a specific account. You can either use your existing GitHub account or create a new one. In any case you need to generate and provide an [API token](https://github.com/settings/tokens).

### ...to perform refactorings based on static code analysis
1. Project needs to be publicly hosted on a analysis service (only [sonarcloud](https://sonarcloud.io/about) is supported at the moment).
2. A unique *Project Key* of the hosted project must be available for the API access of the analysis service.

### ...for the project you would like to refactor with comments from pull-requests
1. Repository needs to be publicly hosted on a file hosting service (only GitHub is supported at the moment).


## How to use the bot
1. If not already done, create a MySQL connection and a user who can access it. Then create an empty database. You need the name of the database in step 3.
2. Import [the project](https://github.com/Refactoring-Bot/Refactoring-Bot) as maven project to your IDE.
3. In your IDE, copy the application_example.yml file, rename it to application.yml and fill the example values with your own.
4. Run the project as Spring-Project. If you use Eclipse, *run as maven build...* and add ``spring-boot:run`` to the goals.
5. If your browser does not automatically open the Swagger-UI (automated GUI), you must do so manually at ``http://localhost:*YOUR_PORT*/swagger-ui.html``.
6. Go to the Configuration-Controller and create a configuration. Here we basically define which account should be used on which repository.
7. If successful, go to the Refactoring-Controller and perform refactorings with comments from pull-requests of GitHub or from a static code analysis of sonarcloud. You will have to chose the configuration you want to use with the configuration ID.