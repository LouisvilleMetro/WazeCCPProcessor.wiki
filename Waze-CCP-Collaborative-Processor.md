This is the place to coordinate our efforts into finishing this project: processing your Waze CCP data feed into AWS using Cloud Formation.  

Currently we have the end-to-end architecture recommendation defined, and have the data being saved to an S3 bucket.  Next we need to add to the Cloud Formation YAML and 1) setup a Lambda to process the JSON files into a RDS, and 2) provide tools to access the data and do analysis.

[See estimated costs.](https://github.com/LouisvilleMetro/WazeCCPProcessor/wiki/AWS-Costs)

Use this space to organized and provide ideas, and then the Projects area to flesh out the to-do lists and tasks.  

Cities interested in providing some AWS coding support
* Louisville, KY
* Boston, MA
* Philly, PA
* Pittsburgh, PA
* NYC, NY

Cities interested and in process of investigating their Waze CCP agreement, then possibly willing to help
* Chicago,IL
* San Francisco, CA
* Denver, CO
* Sacramento, CA

Cities expressing interest in deploying the final product, or the project in general
* Anchorage, AK (forked and deployed by CfA brigade)
* Los Angeles, CA (forked and working on deploying)
* Kansas City, MO
* Seattle, WA
* South Bend, IN
* Nashville, TN
* Bloomington, IN