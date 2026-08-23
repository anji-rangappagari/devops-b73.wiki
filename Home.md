# **Migration conectivity:**
"For the database migration from Azure to AWS, I first established private connectivity using Megaport. I created a Megaport Cloud Router, connected both Azure ExpressRoute and AWS Direct Connect to it, and configured BGP peering.
Once the private link was ready, we set up AWS Database Migration Service (DMS) and configured it for full load plus ongoing CDC replication from Azure MySQL to AWS RDS.
During the migration, I closely monitored replication lag, performed table row count validation, and ran checksum validation on critical tables at regular intervals to ensure data consistency.
After the initial load, I kept the replication running for around 7 days in parallel. Once I confirmed zero lag and data was fully validated, I proceeded with the cutover.
During the maintenance window, I updated the database endpoint in AWS Parameter Store, restarted the application, and switched traffic to the new RDS instance. This helped us achieve a clean migration with almost zero data loss."



"Once the data was fully synced and validated for 7 days with zero lag, we entered a 4-hour maintenance window.
Before starting the cutover, we put the application into read-only mode to prevent any new writes. We also blocked new public traffic at the load balancer level.
During the cutover, we updated the database endpoint in AWS SSM Parameter Store to point to the new RDS instance. Then we restarted the application pods so they picked up the new connection string.
We ran smoke tests and monitored key metrics. Once everything was stable, we opened the traffic back to users.
The replication was one-way from Azure to AWS until cutover. After successful cutover, we stopped the DMS task and made AWS RDS the primary database. We kept the Azure database as a rollback option for the next 48 hours.
Important point is — we had already migrated and deployed the full application stack in AWS before the cutover. So during the maintenance window, we only switched the database endpoint, no code deployment was required."



