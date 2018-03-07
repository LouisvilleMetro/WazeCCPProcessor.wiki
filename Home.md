This is the place to coordinate our efforts into finishing this project: processing your Waze CCP data feed into AWS using Cloud Formation.  

Currently we have the end-to-end architecture recommendation defined, and have the data being saved to an S3 bucket.  Next we need to add to the Cloud Formation YAML and 1) setup a Lambda to process the JSON files into a RDS, and 2) provide tools to access the data and do analysis.

[See estimated costs.](https://github.com/LouisvilleMetro/WazeCCPProcessor/wiki/AWS-Costs)

Use this space to organized and provide ideas, and then the Projects area to flesh out the to-do lists and tasks.  

[See collaborating cities!](https://github.com/LouisvilleMetro/WazeCCPProcessor/wiki/Waze-CCP-Collaborative-Processor)

This is the first project that is part of the [Open Government Collaboration](https://www.gitbook.com/book/open-government-collaboration/welcome/edit) (OGC): city governments pooling technical talent to collaborate on projects with reproducible, impactful results, saving time and money.

## Process

Louisville is organizing willing participants by email and a new Slack channel.  Trying to find out the tech resources (people) available in each city. The first organizational tech call happened Dec 13 ([recap](https://docs.google.com/document/d/10DN3vtHU5eplNfO2r3IXsrtx45MCppT8ROtZ8-nea74/edit)).

We are organizing the city talent pool using Slack for general conversations, and Git Projects and Issues to assign tasks, where people can do code branches then merge back updates.  We started with our [architecture](https://github.com/LouisvilleMetro/WazeCCPProcessor/tree/master/docs) diagrams ([PDF](https://github.com/LouisvilleMetro/WazeCCPProcessor/raw/master/docs/Metro%20Waze%20Proposed%20Architecture.pdf)) and built tasks in Git Projects and allow people to pick cards. General phases are:

**Phase 1**
1. Store Waze data (complete)
1. Lambdas for Data Processor
1. Alarm and notification system
1. Data Store setup, likely Aurora PostgreSQL

**Phase 2**
1. QuickSight and Visualization/Analysis templates

**Phase 3**
1. API Access

See all the projects, cards, and issues organized in our [Git Project area](https://github.com/LouisvilleMetro/WazeCCPProcessor/projects).

## Goal

Louisville's Innovation Team will finish this project no matter what. We will continue to look for funding to pay our tech consultant, and publish the results and code here.  

But by having cities working together pooling our in-house talent, skills and experience, we can complete projects faster and at little cost. We want to gather government employees to work on reproducible tech projects that benefit multiple cities collaboratively.  Louisville is calling this 'Gov in the Open.'


