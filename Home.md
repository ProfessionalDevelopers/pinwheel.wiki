# Deploying to EB

Setup:

1. [Install the EB command-linetools](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install.html)
1. Find the "aws creds" file in the slack channel. Add those lines to ~/.aws/config
1. Create a folder named .elasticbeanstalk in the app directory. Find the "config.yml" file in the slack channel and add it to .elasticbeanstalk

Deploying:

* To deploy the latest code, run `eb deploy` in the application directory. 
* If you're working in a git branch besides master, you will also need to specify the name of the EB environment to deploy to. Currently we only have one environment named pinwheel-env, so you would run `eb deploy pinwheel-env`.