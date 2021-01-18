# Welcome to the ACID wiki!
This is an automated solution for performing fast, error free and consistent database copybacks for SAP Sybase IQ Nearline Storage (NLS) Systems.
Nearline Storage literally means - a portmanteau of Near + Online database storage system.
HANA storage is very expensive & especially with huge SAP BW databases with multiple HANA nodes.
SAP NetWeaver BW offers a near-line storage (NLS) interface that enables customers to separate frequently accessed data (i.e. HANA) from older, less frequently accessed data (i.e. NLS) & still be able to report over this archived data, a temperature based data categorization.

1. ACID is a 6-step solution employing shell scripting with html, which uses the SAP Sybase IQ database utilities and tools to perform this copyback in an error free and sturdy way.
2. This solution can be integrated & orchestrated via any automation orchestration platform like SAP LAMA, UC4 Atomic or Rundeck.
3. Incase you don’t have shared mounts between your source & targets e.g. EC2 servers residing in different VPCs with no VPC peering, for migrating all the data and the control information across the VPCs ACID has “Multithreaded Secure Copy” this works on password less SSH and intelligently determines the required parallelism for migrating the data across VPCs based on –
* Available CPU threads.
* Total files to be copied.
* Parameter configured.

