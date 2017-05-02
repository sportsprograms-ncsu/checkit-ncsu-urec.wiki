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

## Asset Schema Changes

# Deployment

The section below outlines how to create a production version of the application, how to check the application's status on Heroku, and how to deploy a new version of the application.

## Create a Production Version of the Application

## How to Check Heroku Status

## Deploy a New Version