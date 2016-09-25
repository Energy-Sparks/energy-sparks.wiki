Feature list for the Energy Sparks application. Intended as a high-level summary of the functionality that needs to be built.

# Core

Essential features that are required for the first beta version.

## Basic

* Bootstrap based page layout, standard header/footer, etc
* Home, about, contact, user documentation
* Google analytics

## Authentication & User Accounts

Schools will be invited to participate in the application. An administrator will set up their account and do any relevant configuration to enable their data feeds, etc. The school will then be provided with their username and password.

The majority of the site will not require any authentication, although there will be some functionality which is only available to schools (e.g. recording they've carried out some activity to reduce energy usage) and to administrators (e.g. setting up schools, internal reporting).

* User name and password login for users
* [Standard set of security features](https://github.com/BathHacked/energy-sparks/issues/8): password reset, tracking of logins, etc
* Separate user roles: school, admin

## School Pages

The application will provide a public set of pages that lists all of the participating school. Each school will have a public page that acts as a dashboard providing an overview of the school. The overview will include a description of the school (e.g. name, address, etc), their recent activity, and a summary of their current energy usage. People browsing the site will be able to click through to additional information for each activity and a more detailed graph(s) of the school's energy usage.

When a school user is logged into the application they will be able to add, edit or delete their recent activities. An example activity might be switching off lights at the end of the day, or running an assembly on energy efficiency. The activity will be recorded as a basic post, e.g. a title, a description (including links to other material) and a type (to be defined). 

* Index list of participating schools (see competition, below)
* School dashboard
 * description of school
 * activity summary (e.g. last 3 activities)
 * energy usage summary (e.g. energy consumed in last week)
 * score
* Activities
 * add a new activity
 * edit an activity
 * delete an activity
 * list activities for a school
 * view an activity
* School energy graph page showing their usage for last 7 days
 * graph will be annotated to note when the school carried out specific activities in that period

## Administration

Administration functions. These are likely to grow over time

* Schools
 * add a new school
 * edit school details
* Data loading report(s) summarising recent loading activity

## Data Loading

The application will import data from the Bath: Hacked data store. Initially the application will show charts based on the raw energy usage of the school.

* Import gas usage data from the Bath: Hacked data store
* Import electricity usage data from the Bath: Hacked data store

## Competition

* Update the score for a school when they carry out specific activities, e.g. log in, record an activity, etc
* Update the score for a school when they reduce their energy usage by a specific level
* Sort list of participating schools based on their scoring

# Extended

These are features that will be added after the core is completed

## Data Loading

* Import weather (temperature) data from the Bath: Hacked data store
* Import degree day data from degreedays.net
* Calculate normalised energy usage and use this for graphing
* Import solar usage data from BWCE
* ...