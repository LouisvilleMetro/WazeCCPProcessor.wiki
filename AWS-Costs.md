Here we can publish our AWS cost info as the project evolves.

This will vary based on your Waze users base (Waze can tell you yours I think).  Here's an idea of the costs of the Cloud Formation code so far for the raw data 2-minute storage.  

**Louisville**

Louisville started collecting AWS data on Nov 1.  Today it's 2.5GB of data across 26K JSON files in an S3 bucket.  That's 9 cents a month for 2.5GB.   So it's about 2GB of data month.  After a year it will be 24GB, so **50 cents** or so.  

There are Lambdas in the infrastructure now too, but they are in the free tier.

Now that the relational data base is setup, and all the other services, we know more about the final costs.  The whole system is around $200 a month.  The main cost is the RDS that has to run every 2 minutes to ingest data.  We do [have a plan to get the cost to under $100 a month](https://github.com/LouisvilleMetro/WazeCCPProcessor/issues/32) by splitting the database into a real-time and a historic one.