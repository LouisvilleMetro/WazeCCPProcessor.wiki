Here we can publish our AWS cost info as the project evolves.

This will vary based on your Waze users base (Waze can tell you yours I think).  Here's an idea of the costs of the Cloud Formation code so far for the raw data 2-minute storage.  

**Louisville**

Louisville started collecting AWS data on Nov 1.  Today it's 2.5GB of data across 26K JSON files in an S3 bucket.  That's 9 cents a month for 2.5GB.   So it's about 2GB of data month.  After a year it will be 24GB, so 50 cents or so.  

There are Lambdas in the infrastructure now too, but they are in the free tier.

Once we get the relational data base setup, and add other services, we'll know more about the final costs.  Right now we just don't know.  But we are expecting the whole system will be under $300 a month.  The main cost is the RDS that has to run every 2 minutes to ingest data.