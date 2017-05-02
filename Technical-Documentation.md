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

## Create a Production Version of the Application

## How to Check Heroku Status

## Deploy a New Version