# CI/CD with Heroku

## About Heroku
BuildKite listens to your repository so that any time a new PR or a merge to Develop/Master occurs, it automatically deploys that version of the repo to a specified environment. Here, it is listening to the mcbc-roster-frontend repository.

## Steps outline 
Currently, the general steps for Continuous Integration (CI) are as follows:
1. Install packages 
2. Run tests 
3. Build app
4. Deploy to Heroku

More detailed description of these steps will be added and updated once CI is set up.

## Deployment
For Continuous Deployment (CD), the repositories are connected to Heroku like follows:
* Each time a Pull Request is made, Heroku will automatically deploy that branch into a "Review App", i.e. a QA/test environment for you to perform QA and test the changes that have been made, identify any immediate bugs etc.
* Once QA has been performed, tests have passed and the feature branch is merged with the develop branch Heroku will automatically deploy this into the Staging environment where further testing can commence.
* Finally, once all required features for the release has been merged into develop branch and it has been confirmed that there are no issues in staging, the develop branch can be merged into master which will trigger a deployment into Heroku production environment.