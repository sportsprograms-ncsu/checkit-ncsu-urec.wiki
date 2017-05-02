# Overview

This document covers the different components of the application from a technical perspective. Developers should reference this document for help with initial setup, modifying admin users in the application, updating company domain restrictions, and for details on deployment of the checkit-ncsu-urec application.

***Note:*** *Please contact NC State University Recreation professional staff for access to the credentials for the accounts mentioned below.*

# Installation and Setup Guide

[Click here](https://github.com/sportsprograms-ncsu/checkit-ncsu-urec/wiki/Installation-and-Setup-Guide) to view the Installation and Setup Guide for local development.

# Managing Access to the Application

## Designate an Admin User

1. Visit the [mLab](https://mlab.com/) webpage and login.
2. Select the `checkitncsuurecdb` database instance.
3. Select the `users` collection. The collection will display all users that have accessed the application. Users can be easily identified by the `email` or `name` fields.
4. Change the `role` to `1` for the user to be designated an admin user. To remove admin privileges for a user, change the `role` to `0`.

## Update Company Domains

The `companyDomains` restriction for the CheckIT application can be found in the `server/config/default.json` file. The allowed company domains for the application should be entered within quotes and separated by a comma. For example, to allow all users with ncsu.edu and example.com email addresses to access the CheckIT application, set the `companyDomains` field to `["ncsu.edu", "example.com"]`.

To allow users with email addresses from any domain to access the application, leave the company domain field blank (i.e. `[]`).

# Database Information

## Database Manipulation

Database entries for the CheckIT application can be easily manipulated in two ways:
* **Within the application:** Admin users have the ability to manipulate assets from within the application. To **add** an asset, click the 'Add a device' button on the my reservations sidebar. To **edit** an asset, navigate to the asset details page for the asset and click the edit button (pencil). To **delete** an asset, navigate to the asset details page for the asset and click the delete button (trashcan).
* **Using a third party application:** Using a third party application to manipulate the database will give a developer the ability to add, edit, and remove assets, records, and users within the application. This can be done via the [mLab web interface](https://mlab.com/) for the CheckIT NCSU UREC application. This can also be done via [MongoHub](https://github.com/jeromelebel/MongoHub-Mac) (Mac), [MongoChef](https://studio3t.com/) (Windows), or [MongoExpress](https://www.npmjs.com/package/mongo-express) (Web based) for a local or hosted version of the database.

For complete details on how to manipulate assets, records, and users for the CheckIT database, visit the [Database Manipulation page](https://github.com/PointSource/checkit-blueoak/wiki/Database-Manipulation) of the checkit-blueoak wiki.

## Asset Schema Changes

During the development process for the CheckIT NCSU UREC application, a few changes were made to the asset schema. The `os` and `version` fields within the asset schema now have default values set. The ability to view and modify these fields via the edit-add view in the application has been removed.

The decision to remove the fields from the edit-add view and keep default values in the asset schema was made to allow for the ability to easily add the fields back to the application at a later point. Keeping the fields in the asset schema also prevents a potential issue within the database where some assets may have an `os` or `version` and some may not have those fields.

# Deployment

The section below outlines how to create a production version of the application, how to check the application's status on Heroku, and how to deploy a new version of the application.

***Note:*** *The CheckIT NCSU UREC application is hosted on [Heroku](https://www.heroku.com/). The documentation below is specific to the deployment process for the CheckIT NCSU UREC application on Heroku, but can be easily transferred to another site.*

## Access the Production Version of the Application

To access the production version of the application and be able to manipulate it locally, follow the steps below.

1. Login to the [Heroku webpage](https://id.heroku.com/login).
2. Select the `checkit-ncsu-urec` application.
    * *Configurations for the application can be configured via the different tabs on this page.*
3. Select the Deploy tab.
4. Follow the instructions for "Deploy using Heroku Git".
    * The Heroku Git URL can be viewed in the Settings tab.

## Create a Production Version of the Application

Deploying a production version of the application for the first time requires some changes to the configuration of the application. The most recent code for the application (and the code that should be used for deployment) is located on the master branch of the [checkit-ncsu-urec GitHub repository](https://github.com/sportsprograms-ncsu/checkit-ncsu-urec).

Perform the following changes to the code to deploy the application [to Heroku] for the first time:
* Add `googleClientId` to `app.config.json`
* Add `clientId` and `clientSecret` to `default.json`
* Add database credentials to `default.json`
* Add a `Procfile` in the root level of the project directory. Add the following line of code to the file: `web: node server/index.js`.
* Add a `package.json` file to the root level of the project directory. The file should have the following contents:
    ```
    {
        "name": "checkit-ncsu-urec",
        "version": "3.2.0", // This should be updated with the current version of the application
        "main": "server/index.js",
        "dependencies": {
            "bower": "^1.8.0",
            "gulp": "^3.8.11"
        },
        "scripts": {
            "start": "node server/index.js",
            "postinstall": "cd server && npm install && cd ../client && npm install && bower install && gulp build-spa"
        },
        "engines": {
            "node": "^6.x"
        }
    }
    ```
* Add the `express-static` middleware to `default.json`
    ```
    "middleware": [
        "express-monitor",
        "csrf",
        "cors",
        "bodyParser",
        "session",
        "express-static"
    ]
    ```
* Add the express-static key/value pair to `default.json` (add this below the "express" object)
    ```
    "express-static": {
        "www": "../client/dist"
    }
    ```
* Update the `apiHost` in `app.config.json` to API path for the hosted application (<https://checkit-ncsu-urec.herokuapp.com/> for the CheckIT NCSU UREC Heroku application).
* Update the `csrf allowedOrigins` and `cors origin` in `default.json` to include the hosted location of the application (<https://checkit-ncsu-urec.herokuapp.com/> for the CheckIT NCSU UREC Heroku application).

## How to Check Heroku Status

To check the status of the Heroku website, visit <https://status.heroku.com/>. This should be the first step in debugging any issues that arise from the CheckIT application on Heroku not being accessible.

To debug any further issues with the CheckIT application on Heroku, perform the following steps:

1. Open a terminal window and navigate to the Heroku Git repository on your machine (see [Access the Production Version of the Application](#access-the-production-version-of-the-application) for details on how to set this up).
2. Enter `heroku login` and follow the prompts.
3. Enter `heroku logs --tail` to view the most recent Heroku log information and determine the issue.

## Deploy a New Version

Follow the steps below to deploy a new version of the application when the code to be deployed is in the checkit-ncsu-urec master branch on GitHub:

1. Open a terminal window.
2. Merge the code from the checkit-ncsu-urec master branch into the master branch of the Heroku Git repository.
3. Update the version number in the root level `package.json` file.
4. Commit the changes.
5. Enter `heroku login` and follow the prompts.
6. Enter `git push heroku master`. The code will be pushed and the deployment process will start. Output will be printed to the console during the deployment process. When the deployment process finishes, a confirmation will be displayed on the console.