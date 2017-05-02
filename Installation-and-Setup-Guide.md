# Overview

*Installation and setup for the checkit-ncsu-urec application is very similar to setting up the checkit-blueoak application. Please see the [checkit-blueoak Setup and Local Deployment wiki](https://github.com/PointSource/checkit-blueoak/wiki/Setup-and-Local-Deployment) for details on setting up the checkit-blueoak application. Please view the information below for details on setting up the checkit-ncsu-urec application.*

The information below covers initial setup for the CheckIT NCSU UREC application (referred to as the CheckIT application below), starting with a fresh copy of the checkit-ncsu-urec repository, setting up Google credentials, and creating a MongoDB instance. Preparing the application for local web deployment is also outlined. Deploying a production version of the application requires hosting the database and application online and publishing the application. Details on deploying the checkit-ncsu-urec application can be found in the [deployment](https://github.com/sportsprograms-ncsu/checkit-ncsu-urec/wiki/Technical-Documentation#deployment) section of the Technical Documentation.

***Note:*** *Please contact NC State University Recreation professional staff for access to the master account for the CheckIT NCSU UREC application.*

# Initial Setup for Local Development

## Create a Google Project

*The 'Create a Google Project' step has already been completed for the CheckIT application. The Google Project for the CheckIT application can be viewed [here](https://console.developers.google.com/), using the master account credentials for login.*

1. The first step to get the CheckIT application up and running is to create a new Google project.
2. First, navigate to this URL: https://console.developers.google.com/
3. Next, click on ‘Credentials’ in the slide-out menu on the left.
4. Follow the steps provided by Google to create a new project or choose an existing project to use.
5. Once Google finishes creating your project you should be on the ‘Credentials’ page of your project; if not navigate to that page.

## Google Client ID and Secret

*The 'Google Client ID and Secret' step has already been completed for the CheckIT application. The Client ID and Secret for the CheckIT application can be viewed [here](https://console.developers.google.com/), using the master account credentials for login.*

1. In the ‘Create credentials’ drop down select ‘OAuth client ID.’
2. Follow the steps below for creating credentials for local/web deployment.

### Local/Web Deployment

1. For now, set the application type to ‘Web application’ (This will be different if deploying to an Android or iOS device).
2. Fill in the ‘Authorized JavaScript origins’ (the port number is specified when running the ‘gulp’ command)
    * Local: http://localhost:3001
    * Production: http://server_host:port_number
3. Fill in the ‘Authorized redirect URIs’
    * Local: http://localhost:3001/oauth2callback
    * Production: http://server_host:port_number/oauth2callback
4. Click ‘Create’ and save the clientID and client secret for later use.

## Create a Local MongoDB

The instructions below create a local instance of a MongoDB database. Therefore, each user must have his/her own local database to use for development.

1. First, install mongoDB for your OS following these steps: https://docs.mongodb.com/manual/administration/install-community/
2. Once your mongoDB is up and running your host name should be printed out in the terminal. Open a connection to the local database and keep that running for the duration of running the application. For a production version, the database should be hosted on a server.

# Local Development Setup

Clone the checkit-ncsu-urec repository:

`git clone git@github.com:sportsprograms-ncsu/checkit-ncsu-urec.git`

or

`git clone https://github.com/sportsprograms-ncsu/checkit-ncsu-urec.git`

Navigate to the project directory and perform the following steps:

### Server

1. Navigate to the server directory and run `npm install`
2. Once the dependencies have finished installing, open up `config/default.json`
3. Under the google field input the `clientId` and `clientSecret` you created earlier.
4. Under the `mongodb` field set `isTestDB` to `true`.

### Client

1. Navigate to the client directory and run `npm install` and `bower install`
2. Once the dependencies have finished installing, open up `src/app.config.json`
3. In the `apiHost` field input `http://localhost:3000/`
4. In the `googleClientId` field input your google client ID.

# Local Web Deployment

To run the application in your browser run the following commands:

* **Server:** In one terminal window, navigate to the server directory and run `nodemon` to start the server
* **Client:** In another terminal window, navigate to the client directory and run `gulp serve-spa` to start the client