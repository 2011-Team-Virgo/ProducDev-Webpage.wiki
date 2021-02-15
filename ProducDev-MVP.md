## About: 
* A VSCode extension that runs in the background tracking a user’s total amount of time spent and characters typed in a particular project file.

## Features:
* Tracks total time spent within project file
* Tracks total number of characters typed into a project file
* Provides analytics within browser in a dashboard style format

## Inspiration:
* Gives a more detailed idea of the effort a dev has put into a certain project or feature. This allows an employee to be better prepared for situations like an annual performance review, as well as new job searches.

## Motivating Questions and Concepts:
* How does a developer quantify the amount of effort put into an application?
* Performance reviews and similar situations are often qualitative and can be arbitrary. 
* What if the data you needed for job interviews and PR’s was being collected in the background all the time while you code?

## Problem Statement:
* It’s difficult to measure the amount of time and effort a dev spends within a particular project file or directory.

## Solution:
* ProducDev is a tool that provides the needed metrics and analytics a dev needs relative to the amount of work they did on a project.

## Use Cases and User Experience:
* As a user, I want a tool that tracks the amount of work I put into my projects, in terms of amount of time spent and number of keystrokes.
* As a user, I want to be able to view the metrics of my effort with concise charts and visualizations.
* As a user, I want the ability to run analytics on multiple directories at once.
* As a user, I want to be able to toggle ProducDev from enabled to disabled within VSCode.
* High Level Tasks and Project Milestones:
* As a guest not logged in, I wanted to be able to:
* View a description of the app and have the ability to sign up
* Link to install extension
* Ability to install extension from vscode
* As a logged in user, I want to be able to:
* access a deployed version of the website so I can view my analytics.
* Filter analytics to render different views
* No one else should be able to edit my information except me.
* Enable and disable extension within vscode
* As an administrator, I want to be able to:
* have validated data to ensure reliability.
* i.e. each customer that creates an account should only be able to do so once with a single email address.
* have full rights to make backend requests.
* No one else should have access.
* view user information.
* As an engineer, I want to:
* have a well-seeded database so that I am able to simulate a number of different scenarios for user stories.
* user data to be secure so that no one can unrightfully manipulate information.

## Challenges:
* We are all not well-versed using Typescript.
* Requests between extension and browser.
* Learning curve of data visualization tools, like D3

## Proof of Concept:
* Extension set up
* metrics being captured
* data from web and ext connected to db
* user can view some info on web

## Tech Stack:
* JS
* Typescript
* Node
* React/Redux
* Material UI
* Recharts
* Firebase


## Deployment:
* Firebase
* Get started: https://firebase.google.com/docs/hosting/quickstart

## Wireframe:
* Link on project board

## API:
* https://code.visualstudio.com/api

## Schema Design:
* NOSQL db

## Resources
* https://code.visualstudio.com/api/get-started/your-first-extension
* Firebase: https://firebase.google.com/docs/database/web/read-and-write