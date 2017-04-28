# Clone the Repo

In order to get the code, go ahead and clone the repo at [Github Link](https://github.com/dinabenayadcherif/eecs-393-app.git). The code won't immediately run unless you have a couple things set up first though! 

# Setting up Google App Engine

Currently, the site is live at [Demo Site](eecs393-spring2017.appspot.com). However, if you'd like to run the code yourself, for whatever reason, you'll need to setup Google App Engine on your local machine. This app was developed in the **Python Standard environment** using Python 2.7. There is excellent documentation to get started at [Google Cloud's website](https://cloud.google.com/appengine/docs/standard/python/quickstart) but the main steps are reproduced below: 

1. Install Python 2.7, if you don't have it already
2. [Download the SDK](https://cloud.google.com/appengine/docs/standard/python/download)
3. Run `gcloud components install app-engine-python`
4. Run `gcloud components install app-engine-python-extras`
5. Depending on your OS, get access to the Google Cloud SDK Shell
6. Navigate to the root folder of the git repo
7. Run `dev_appserver.py app.yaml`
8. The app should be open at [http://localhost:8080/](http://localhost:8080/)
 
## Deploying a New App

If you would like to deploy the application, you'll need ownership of the project. _Yigit, this has been granted to you at your case ID if you'd like to see the interface_

With ownership, do the following: 

1. Navigate to wherever your `app.yaml` file is for the project
2. Run `gcloud app deploy`
3. Follow the prompts on the screen

[More Help with GAE](https://cloud.google.com/appengine/docs/standard/python/quickstart)

# Changes Since Demo

There have been a number of improvements to the application since the demo we had last week, that we wanted to highlight below as a sort of Changelog. 

* Added remove document functionality
* Fully reformatted CSS to more effectively use Bootstrap for different resolutions
* Implemented multiple course item (with same name) check
* Reformatted Course Item Description date/times for user friendliness
* Implemented scroll for individual panes
* Implemented check to ensure documents are uploaded for one course item
* Reformatted buttons
* Changed selected item style
* Added CWRU favicon
* Changed title of site
* Other general, stylistic changes

# Known Errors

* Error with chat "send" button display on Macs
* (On dev_appserver only) If two documents are tried to be removed without refreshing, the url doesn't redirect properly

# Moving Forward

Moving forward we have a couple ideas on improvements that could be made:

* Requesting developer key access, now that app is live and secure, from CWRU Canvas team so all students can use it.
* Transitioning away from GAE, and hosting separately (due to many issues in deployment and back-end framework GQL)
* Implementing timestamps for chat users