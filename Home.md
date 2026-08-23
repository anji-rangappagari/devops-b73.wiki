# **Migration conectivity:**
"For the database migration from Azure to AWS, I first established private connectivity using Megaport. I created a Megaport Cloud Router, connected both Azure ExpressRoute and AWS Direct Connect to it, and configured BGP peering.
Once the private link was ready, we set up AWS Database Migration Service (DMS) and configured it for full load plus ongoing CDC replication from Azure MySQL to AWS RDS.
During the migration, I closely monitored replication lag, performed table row count validation, and ran checksum validation on critical tables at regular intervals to ensure data consistency.
After the initial load, I kept the replication running for around 7 days in parallel. Once I confirmed zero lag and data was fully validated, I proceeded with the cutover.
During the maintenance window, I updated the database endpoint in AWS Parameter Store, restarted the application, and switched traffic to the new RDS instance. This helped us achieve a clean migration with almost zero data loss."
