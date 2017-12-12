This is the place to coordinate our efforts into finishing this project: processing your Waze CCP data feed into AWS using Cloud Formation.  

Currently we have the end-to-end architecture recommendation defined, and have the data being saved to an S3 bucket.  Next we need to add to the Cloud Formation YAML and 1) setup a Lambda to process the JSON files into a RDS, and 2) provide tools to access the data and do analysis.

[See estimated costs.](https://github.com/LouisvilleMetro/WazeCCPProcessor/wiki/AWS-Costs)

Use this space to organized and provide ideas, and then the Projects area to flesh out the to-do lists and tasks.  

[See collaborating cities!](https://github.com/LouisvilleMetro/WazeCCPProcessor/wiki/Waze-CCP-Collaborative-Processor)

## Process

Louisville is organizing willing participants by email and a new Slack channel.  Trying to find out the tech resources (people) available in each city. An organizational call will happen soon.

Once we have a talent pool, we will use Slack to organize, Git Projects and Issues to assign tasks, and people can do code branches then merge back updates.  We will use our [architecture](https://github.com/LouisvilleMetro/WazeCCPProcessor/tree/master/docs) diagrams ([PDF](https://github.com/LouisvilleMetro/WazeCCPProcessor/raw/master/docs/Metro%20Waze%20Proposed%20Architecture.pdf)) to build tasks in Git Projects and assign to resources:

1. Store Waze data (complete)
1. Lambdas for Data Processor
1. Alarm and notification system
1. Data Store setup, likely Aurora PostgreSQL
1. QuickSight and Visualization/Analysis templates
1. API Access

## Goal

Louisville's Innovation Team will finish this project no matter what. We will continue to look for funding to pay our AWS consultant, and publish the results here.  

But by having cities working together pooling our in-house talent, skills and experience, we can complete projects faster and at little cost. We want to gather government employees to work on reproducible tech projects that benefit multiple cities collaboratively.  


