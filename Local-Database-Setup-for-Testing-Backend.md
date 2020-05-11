The database used is located seperated from the project on a remote server and will not be available for testing Back end development work on your local computer.
For this reason, if you are working eon backend tickets and you need to test your code lcoally, you will need to setup a local PostgreSQL database. This document gives information regarding this setup.

1. Install [PostgreSQL](https://www.postgresql.org/) on your local computer. Follow the online documentation to get it up and running.

2. When you have your database running use any of the DB management tools (psql, pgAdmin, etc) to execute the SQL at the end of this document for your database:

3. If the SQL has executed without errors, you need to create a ```.env``` text file in the root directory of your repository. In the file you need to put **your** database credentials:

- ```DB_HOST='Value'```

- ```DB_NAME='Value'```

- ```DB_USER='Value'```

- ```DB_PASS='Value'```

Please add the ```.env``` file to ```.gitignore```, otherwise you will expose your database credentials.

4. After these steps, you can use [Knex.js](http://knexjs.org) to connect to your database exactly as you would connect to the production database (ie. you can pull the code exactly as it is). Your database will be an exact copy of the production database, without the user details. 

If you run into any problems, or have questions, please raise these on the Slack Workspace.