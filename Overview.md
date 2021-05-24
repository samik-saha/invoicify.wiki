Overview
Invoicify is tool for contractors to record and bill companies for services.

Each invoice contains brief details about the products and services purchased. These products and services are commonly referred to simply as items on the invoice. Overall the software works like so:

A contractor creates an invoice when a company purchases a good or service.
They add items to the invoice for services rendered.
The invoice is sent to the companies for payment.
The contractor marks the invoice as paid when company pays the invoice.
Setup
Here is a checklist of things you should do in order to ensure success:

Create a Gradle project from start.spring.io 
Ensure you have ALL dependencies you will need.
Extract project and make initial commit
Create GitHub repo
Add all team members to repo
Add Wes whediger and David davidgrieser to your repo
Setup remote for project and push intial commit
Start project on GitHub to track work to do
Create issues for the following
TWA.md
README.md setup
Docker setup
Dockerfile
Docker Spring Profile
docker-compose.yml (optional)
Heroku setup
Need Configuration In App
Need App on Heroku to deploy to
GitHub Actions
Gradle Build/Test
Heroku Deploy
Feature Stories/Issues
Use Extreme Programming to Accomplish as many features in the next 2 weeks as possible.
????
Profit
Requirements
Must have API specs for all endpoints, use Spring REST Docs.
Must have integration tests and unit tests.
As always TDD is expected.
Utilize Spring Profiles and Docker enable multiple run environments.
A local application running in Docker that uses Docker Postgres as DB. Provide instructions on how to run this.
A deployed application on Heroku that uses Heroku Postgres as DB.
App should be deployed to Heroku via GitHub Actions
App should be restartable and still persist all data on Heroku.
Not Required
Spring Security
Github Actions
Use Github Actions to create a deployment pipeline for your project. The pipeline should at least:

Test the app
Build the image
Deploy the service (manually or automatically)
Use the Github Actions guide  to aid you.

API Documentation
Your application should include full Spring REST documentation for:

Endpoints
Request details
Response details
Error responses
API Responses
All responses must return the following information:

The status code of the response
The status message for the response
The data requested: lists must be an array and individual items must be an object/hash
Project Schedule
Everyone will continue to attend classes every evening from 5pm - 7pm CST; Saturdays 9am - 4:30pm CST. You'll have access to breakout rooms where you and your teammates can gather for meetings and pair program. You can move freely from room to room and you're expected to do so.

Instructors will continue to be available to you during these times, but you're expected to manage your own schedules. Coordinate lunch hours, break times, work and planning.

Event	Date	Details
Project Inception	Thursday, May 6	Kickoff! Teams will have staggered meetings with the client to understand the project.
Team Demo to PO	Every Friday	Teams will demo their features to Product Owners in 20 minute blocks.
Team Retros	Every Friday	Retros are up to 1 hour long and no more than that. Use tools like Retro.io for engagement.
Iteration Planning 1	Saturday, May 8	Pull stories from the backlog to work on for the current iteration.
Iteration Planning 2	Saturday, May 15	Pull stories from the backlog to work on for the current iteration.
Iteration Planning 3	Saturday, May 22	Pull stories from the backlog to work on for the current iteration.
Feature Freeze	Monday, May 24	Teams cannot add any new features to the app, only updates to existing features.
Code Freeze	Tuesday, May 25	No more code. Apps are feature complete and bugs are squashed.
Presentation Practice	Wednesday, May 26	Teams will practice delivering a 5-10 minute presentation for the last day of the course.
Presentation Practice	Thursday, May 27	Teams will practice delivering a 5-10 minute presentation for the last day of the course.
Graduation/Present	Friday, May 28	Most likely be a early afternoon meeting with teams, instructors, and stakeholders
Instructions
Team repositories have been created and configured by your instructors. Your Kanban boards are fully automated (see Project Management). Each team is able to manage their own repositories and project board. This means you can add cards to the board and move them around.

Teams
SMS
John Tansor
Selva Sabapathy
Maanickavasagam Arivarasu
Sebin Francis
Ravindran Chellappa
100 Percent
Iqbal Jamadar
Sunita Kumari
Zxander Rodriguez
Rohit Ranjan
Chaos
Rajendra Prasad Nettem
Mayank Aeron
Samik Saha
Vinay Pandey
Java Pundits
José Antonio Vega Ruiz
Koustav Bhar
Mohammad Javed
Raghavendra Singh
Groot
Christopher Diehl
Varadharajan Thiagarajan
Mothilal Aadhiya Gopalakrishnan
Zackry Neagley
Breakout Rooms
Please don't use the Instructor room. There are far more of you than us so it's not a good place for help. Simply notify us on Slack as usual and we'll come to you.

On your team repository, the issue tracker has a list of stories to get you started. The issues are NOT in any particular order. One of the challenges of this project is your team must properly prioritize your own work, do your own research and come up with your own implementation of the app.

Your goal each iteration is to deliver every feature currently in the "In Progress" column. Your final project should include:

a Team Working Agreement
CICD Pipeline (container deployment with Docker)
External database (cloud service)
Configuration management with Spring Profiles (minimum: development and production)
Full API documentation using Spring REST Docs
At least 90% test coverage
Instructors are both your client and project leads. We've taken care of a lot of the administrative setup required to run a team project so that you can focus on planning and developing your apps.

Project Organization
Kanban boards will automatically track the progress of issues and pull requests. Your team will keep this up to date each iteration by adding new stories and tasks. It is your project to manage.

Avoid adding too many management tools: you have to be able to upkeep and manage everything your team uses everyday.

Github Projects: Created just like Speedway. Include TWA.md. Get the most out of it by taking advantage of its Project/PR/Issue features.
reetro.app: We've already been using it as a class and everyone is familiar with it. https://www.reetro.app/
Finally, during inception, your team should think about who will be responsible for keeping the board up to date, who will take meeting notes, who's on call for deployment issues, etc. Of course, everyone will share in these duties but its good to have a designated person who will keep an eye on them. You could even decide to take turns each week to juggle these responsibilities.

Reminder
Everyone in this course is a working adult with family and other responsibilities to attend to in addition to this training. Be there for one another and remember that your team looks forward to your full participation on this journey!

Collaboration
Teams are evaluated based on how well you collaborate to develop the app. This includes: the state of your Kanban board, commit messages, PRs and code reviews. Instructors are looking for your contributions as a collaborator to your teams repository.

Be kind to your teammates and be a thoughtful reviewer. Code reviews should be timely. Don't make anyone wait hours before a review -- do equal parts submitting PRs and reviewing PRs. Give it as much priority as your own pull requests.

We strongly encourage development during classroom hours only. We've provided a schedule that your team should be able to comfortably complete the project within.

Workflow
Use the dev cycle for your daily working routine. In addition, your team will need to manage the Kanban by:

Moving tasks/stories each iteration to the "In Progress" column of your board
Create new tasks/stories for each iteration.
During Iteration Planning, your team should break down stories into tasks as needed. Of course, some stories may be very small and not require breaking down. But some will. Use team meetings as an opportunity to add current iteration work to the Kanban.

It's a good idea to establish one or two project administrators who will make sure new items are added to the Kanban during team planning.

Additional Resources
Project Pipelines
Project Organization
Iteration Planning