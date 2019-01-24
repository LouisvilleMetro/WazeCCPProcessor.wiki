This is the place to coordinate our efforts into finishing this project: processing your Waze CCP data feed into the cloud using Terraform.io for Amazon AWS, Microsoft Azure, and Google Cloud.

Currently we have the end-to-end architecture complete, have the data being saved to a S3 bucket, and a relational database setup.  Next we need to finish the APIs, and provide more tools to access the data and do analysis on defined use cases. [See estimated cloud costs.](https://github.com/LouisvilleMetro/WazeCCPProcessor/wiki/AWS-Costs)

## Premier Project Sponsors

Organizations that are helping to fund, manage, promote, and support the project.

![Sponsors](https://raw.githubusercontent.com/LouisvilleMetro/WazeCCPProcessor/master/docs/images/sponsors.jpg)

### Silver Sponsors ($1-4K)

1. [Centennial, CO](http://www.centennialco.gov/)
1. [InterDev](https://www.interdev.com/)

### Gold Sponsor ($5-9K)

1. ...

### Platinum Sponsor ($10K+)

1. ...

If you are a government who wants to help out or needs help with implementation, see our optional [annual support tiers](https://i.imgur.com/wmwmKrZ.jpg) to get your logo here and help set the direction of the project.

For details on these collaborations, see the [City Contribution Credits](https://github.com/LouisvilleMetro/WazeCCPProcessor/wiki/City-Contribution-Credits) page.

## Collaboration

This Wiki space is used to organized and provide ideas, and then the Projects area to flesh out the to-do lists and tasks with Git Issues.  

This is the first project that is part of the [Open Government Coalition](https://open-government-coalition.gitbooks.io/welcome/content/) (OGC): governments pooling technical talent to collaborate on projects with reproducible, impactful results, saving time and money.

[See collaborating govs, partners, and who has used the project!](https://github.com/LouisvilleMetro/WazeCCPProcessor/wiki/Waze-CCP-Collaborative-Processor)

## News and Updates

_January, 2019_ - **Private Contributor**. [InterDev](https://www.interdev.com/) contributes funding to help finish v3.0 development at the silver level.

_January, 2019_ - **City Contributor**. Centennial Colorado becomes the second city to contribute funds to the development efforts at the silver level.

_December, 2018_ - **Release v3.0 Almost Done**. [Version 3.0](https://github.com/LouisvilleMetro/WazeCCPProcessor/releases) is nearing completion.  We need a bit more funding to finish the work and provide update scripts for current users.  

_April 24, 2018_ - **Amazon Sponsoring Project Development**. Amazon has sponsored AWS Certified Partner Slingshot to develop the entire Proof of Concept.
This provides resources for Slingshot to complete the database, APIs, Map, and Traffic Study Tool. Slingshot is doing the work while collaborating with govs on Git. The benefit is development moves much faster, and govs can focus on needs and use cases more than code.

Amazon is also proving AWS credits to US govs who contribute funding to Slingshot for the sustainability and reliability of the project, which is important to Waze.  This gov funding supports road map coordination and planning, Github code management (mergers, pull request auditing, code cleaning, QA), implementing features, project management, and updates as Waze data feed and the cloud services’ offerings change.   More details coming soon.

Louisville is offering to help project management these efforts and coordination for free to help keep the project successful.

_March 30, 2018_ - **Company Working on Project for Free**. An established local company in Louisville, KY called [Slingshot](http://www.yslingshot.com) has volunteered to complete all of [Phase 1](https://github.com/LouisvilleMetro/WazeCCPProcessor/projects/1) starting next week!  They have Terraform skills and are AWS Certified developers.  They did most of the work you see in this repo in conjunction with the city for just $2K, and really understand the Waze data and use cases.  They'll be developing in the open here with all of us on Git in this [branch code](https://github.com/LouisvilleMetro/WazeCCPProcessor/tree/feature/terraform-buildout) and in Slack.


## Similar Open Source Efforts

* Joinville Brazil has [published their code](https://github.com/GabrielBogo/Joinville-Smart-Mobility) which is Python and PostgreSQL based and has predictive modeling.  They are looking at merging into this effort.
* Andrew Stauffer has created a processor using [Koop.js](http://koopjs.github.io/) for ESRI and the [code is here](https://github.com/jseppi/koop-geojson-file) and it looks like a very good solution.
* Kentucky Department of Transportation will soon be sharing code for a Kafka/Spark/Hadoop solution.
* Debrecen Hungary has a project they will be sharing.

_Closed Source Efforts_

* USDOT is building a system called the Secure Data Commons that will allow partners to view historic Waze data for their area in a secure online system.  The code won't be shared, but the system will be free. [PDF Presentation](https://www.its.dot.gov/presentations/2017/Waze_Partner_Summit20171017.pdf)
* ESRI has a server you can buy called the GeoEvent Processor that has a Waze feature layer already setup.
* OpenDataSoft has a [Waze module](https://www.opendatasoft.com/2017/06/28/opendatasoft-partners-waze-deliver-unprecedented-transportation-oriented-smart-cities-initiative/) that you can use if you pay for their product.
* [Trafmine](https://trafmine.com/how-it-works) has an online site that lets you view area historic Waze data on a map.
* [Carto and Traffico](https://carto.com/solutions/traffico/) are partnering on a paid solution.

## Process

Louisville is organizing willing participants by email and a new Slack channel.  Trying to find out the tech resources (people) available in each city. The first organizational tech call happened Dec 13 ([recap](https://docs.google.com/document/d/10DN3vtHU5eplNfO2r3IXsrtx45MCppT8ROtZ8-nea74/edit)).

We are organizing the city talent pool using Slack for general conversations, and Git Projects and Issues to assign tasks, where people can do code branches then merge back updates.  We started with our [architecture](https://github.com/LouisvilleMetro/WazeCCPProcessor/blob/feature/terraform-buildout/docs/Current%20Architecture.png) diagrams and built tasks in Git Projects and allow people to pick cards. General phases are:

**Phase 1** - (complete) [Project Link](https://github.com/LouisvilleMetro/WazeCCPProcessor/projects/1)
1. Store Waze data (complete) - [Read instructions on how to deploy it here](https://github.com/LouisvilleMetro/WazeCCPProcessor)
1. Lambdas for Data Processor (complete)
1. Alarm and notification system (complete)
1. Data Store setup: Aurora PostgreSQL (complete)

_Look at our progress on completing Phase 1 here_: [branch code](https://github.com/LouisvilleMetro/WazeCCPProcessor/tree/feature/terraform-buildout) - [architecture diagram](https://github.com/LouisvilleMetro/WazeCCPProcessor/blob/feature/terraform-buildout/docs/Current%20Architecture.png) - [issues list](https://github.com/LouisvilleMetro/WazeCCPProcessor/issues?q=is%3Aissue+label%3A%22Phase+1+RDS%22+sort%3Acreated-asc)

**Phase 2** - (in progress) [Project Link](https://github.com/LouisvilleMetro/WazeCCPProcessor/projects/2)
1. QuickSight and Visualization/Analysis templates
2. Historic and real-time map

**Phase 3** - (in progress) [Project Link](https://github.com/LouisvilleMetro/WazeCCPProcessor/projects/3)
1. API Access

**MultiCloud Support** - (in progress) [Project Link](https://github.com/LouisvilleMetro/WazeCCPProcessor/projects/4)

See all the projects, cards, and issues organized in our [Git Project area](https://github.com/LouisvilleMetro/WazeCCPProcessor/projects).

## Goal

Louisville's Innovation Team is project managing the project roadmap with Slingshot and other cities, funded by Amazon.  We will continue to look for funding to sustain the project, and publish the results and code here.  

But by having cities working together pooling our in-house talent, skills and experience, we can complete projects faster and at little cost. We want to gather government employees to work on reproducible tech projects that benefit multiple cities collaboratively. See the [Open Government Coalition](https://www.govintheopen.com) for more details.


