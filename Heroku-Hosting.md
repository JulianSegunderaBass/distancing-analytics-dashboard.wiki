We're using web dynos offered by Heroku which allow us to run scripts from the Heroku dashboard CLI. As of now we only have two:
* The first is run whenever the dashboard URL is loaded which starts the Node application
* The second executes the seeder file which resets the database with pre-defined test values. This file may be accessed [here](https://github.com/JulianSegunderaBass/distancing-analytics-dashboard/blob/master/seeder.js).

Heroku also detects any changes to the master branch of this project repository, so any pushes will initiate a rebuild of the application on Heroku's side which will be monitored in the Heroku activity log.