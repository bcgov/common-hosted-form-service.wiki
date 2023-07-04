[Home](.) >  [Developer](Developer) > [Deployment](Deployment) > **S3 Object Storage**
***

* Requesting S3 Object Storage
* Migrating Between S3 Buckets
* Creating a New User
* Create New S3 Bucket and Add User to ACL
* S3 Bucket Validation

![image](https://user-images.githubusercontent.com/87393930/236027850-e5d681fc-126a-47d5-b6d4-286a4c6991c6.png)




## What is Object Storage?

The Object Storage Service is for Ministry and Greater Public Sector clients to store data as objects using standard protocols including S3, NFS, and HTTPS. The S3 compatible storage is a Dell ECS Enterprise Object Storage, providing a scalable, secure, fully managed object storage platform with high availability and enterprise features. Data put into Object Storage will be mirrored by the OCIO between Calgary and Kamloops, with a failover function in the event that one data center is unavailable. The replication of data is asynchronous and constant. There are no data backups within Object Storage as it is meant for archival data.





## Requesting Object Storage

Object Storage requests are handled through the Information Management Branch (IMB) Service Desk, the iStore preparer for several business areas within CITZ. The person submitting the request must be a MySC authorized requestor. 

To submit an iStore Request: 

Navigate to the [Citizens' Services Hub](https://intranet.gov.bc.ca/thehub/tools-and-resources/forms-manuals/forms/istore-requests) and scroll down to the bottom of the page. Under the “Hosting & SharePoint” dropdown,  click on “Application Services“ to download the “Application Hosting Services“ form. 

Select the “Object Storage” option under the “Custom Hosting Services” section. 

Email the completed form to: [CITZIMBSD@gov.bc.ca](mailto:CITZIMBSD@gov.bc.ca)

A confirmation Ticket Tracking Number will be sent to you from open to close of your ticket which must be referenced for correspondence with IMB about your request. 

The status of your ticket can be tracked by visiting the [CITZ IMB Service Desk](https://imbsd.gov.bc.ca/).
The Object Storage Service is for Ministry and Greater Public Sector clients to store data as objects using standard protocols including S3, NFS, and HTTPS. The S3 compatible storage is a Dell ECS Enterprise Object Storage, providing a scalable, secure, fully managed object storage platform with high availability and enterprise features. Data put into Object Storage will be mirrored by the OCIO between Calgary and Kamloops, with a failover function in the event that one data center is unavailable. The replication of data is asynchronous and constant. There are no data backups within Object Storage as it is meant for archival data.

Requesting Object Storage
Object Storage requests are handled through the Information Management Branch (IMB) Service Desk, the iStore preparer for several business areas within CITZ. The person submitting the request must be a MySC authorized requestor. 

To submit an iStore Request: 

Navigate to the [Citizens' Services Hub](https://intranet.gov.bc.ca/thehub/tools-and-resources/forms-manuals/forms/istore-requests) and scroll down to the bottom of the page. Under the “Hosting & SharePoint” dropdown,  click on “Application Services“ to download the “Application Hosting Services“ form. 

Select the “Object Storage” option under the “Custom Hosting Services” section. 

Email the completed form to: [CITZIMBSD@gov.bc.ca](mailto:CITZIMBSD@gov.bc.ca)

A confirmation Ticket Tracking Number will be sent to you from open to close of your ticket which must be referenced for correspondence with IMB about your request. 

The status of your ticket can be tracked by visiting the [CITZ IMB Service Desk](https://imbsd.gov.bc.ca/).





## Migrating Data Between S3 Storage Buckets Using Rclone

Rclone is a command-line program to manage files on cloud storage. It is a feature-rich alternative to cloud vendors' web storage interfaces, supporting over 40 storage products including Amazon S3. 

### What can Rclone do for you?

*  Backup (and encrypt) files to cloud storage
*  Restore (and decrypt) files from cloud storage
*  Mirror cloud data to other cloud services or locally
*  Migrate data to the cloud, or between cloud storage vendors
*  Mount multiple, encrypted, cached or diverse cloud storage as a disk
*  Analyze and account for data held on cloud storage using lsf, ljson, size, ncdu
*  Union file systems together to present multiple local and/or cloud file systems as one

### Download
Navigate to the [Rclone downloads](https://rclone.org/downloads/) page and download Rclone on your local machine.
