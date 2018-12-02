# **S3 101**
***
1. S3 stands for Simple storage service
2. It provides object storage with secure, and highly-scalable. So, Its a object-based storage. Data is spread across multiple devices and facilities. 
3. It is easy to use with a simple web services interface to store and retrieve any amount of data from anywhere on the web.
4. It allows u to upload files.
5. files can be from 0 bytes to 5 TB.
6. There is unlimited storage but keep in mind Amazon charge you on per GB basis. ITS NOT FREE. ITS PAY OF WHAT U USE kinda service.
7. Files r stored in buckets
8. S3 is a universal namespace. Its name is unique.
9. https://s3-eu-west-1.amazonaws.com/awswiki     ==> https://regions3-region.amazonaws.com/bucketname
10. when u upload a file to s3, u will receive HTTP 200 code if upload was successful.

## **Data Consistency model for S3**
***

1. Read after write consistency for PUTS of new objects.
2. Eventual consistency for overwrite PUTS and DELETES (Can take some time to propogate across all over regions).
3. S3 is a simple key-value store
4. key (name of the object)
5. value (this is data and is made up of a sequence of bytes)
6. Version ID (imp for versioning)
7. Metadata (data about data)
8. Subresources: Access Control List (ACL), Torrent (not an exam topic)

## **S3 Basics**
***

1. SLA is 99.99% availability of s3 platform and s3 information.
2. Tiered Storage available (storage is available in multi zones). There are diff storage classes in s3.
3. Life cycle management (if a file is over 30 days old, we can move from 1 storage tier to another and we can archive it to glacier).  
4. Versioning
5. Encryption
6. Secure data using ACL (secure in file level) and bucket policies (secure bucket level).

## **S3- Storage Tiers/classes**
***

1. **S3 Standard:** 99.99% availability, durability, stored across multiple devices (discs) in multiple facilities (AZs), and is desinged to sustain the loss of 2 facilities concurrently.
**AZ>=3**
**Min. capacity per obj is N/A**
**Min. Storage duration charge is N/A**
**Retieval fee is N/A**

2. **S3 - IA (Infrequently Accessed):** for the data that is accessed less frequently, but requires rapid access when needed. Lower fee than S3, but you are charged a retrieval fee. Data is stored in multiple disks and multiple facilities.
**AZ>=3**
**Min. capacity per obj is 128kb**
**Min. Storage duration charge is 30 days**
**Retieval fee is per GB**

3. **S3 one zone - IA:** Want a lower-cost option for IA data, but do not require the multiple Availability ZOne data resilience.
**There is only 1 AZ.**
**Min. capacity per obj is 128kb**
**Min. Storage duration charge is 30 days**
**Retieval fee is per GB**

4. **Glacier:** It is very cheap, but used for archival only. It comes in 3 standards. SLA and durability is N/A
a. Expedited: Retieval time is within minutes and fee would be higher than other standards.
b. Standard: A standard retieval time takes 3-5 hrs.
c. Bulk: 5-12 hrs

For glacier,
**AZ>=3**
**Min. capacity per obj is N/A**
**Min. Storage duration charge is 90 days**
**Retieval fee is per GB**

5. Reduced Redundancy

6. 
## **S3 - Charges**
***

Charged for:
1. Storage
2. Requests
3. Storage management pricing (tags i.e metadata)
4. Data transfer pricing (dat amoving from one region to other)
5. Transfer Accelerration: It enables fast, easy, and secure transfers of files over long distances b/w ur end users and an s3 bucket. It takes advantage of amazon cloudfront's globally distributed edge locations. As the data arrives at an edge location, data is routed to s3 over an optimized network path.


**Note:** It is not to install OS.


## **Create an S3 Bucket**
***

1. **While viewing S3 is global. it is NOT region specific.** 

2. **But When u create one it asks for you to select region**

3. Bucket name should start with lowercase letter

4. Object-level logging can be chosen using AWS Cloudtrial for an additional cost.

5. Monitor requests in ur bucket for an additional cost.

6. You can select option to automatically encrypt objects store in bucket.

7. Static website hosting is done in S3

8. There will be 4 levels of permissions that are available like: 

a. Public access settings 
b. Access control list (ACL)
c. Bucket policy
d. CORS (Cross-Origin Resource Sharing) configuration

9. Under management there are 5 levels/types:

a. Lifecycle
b. Replication
c. Analytics
d. Metrics
e. Inventory

**Note:** 

During "set permissions" while you are uploading, you will have options to manage users, and Access for other AWS accounts.

During "set properties", you will have options like "storage class" (Note: There are 6 types of S3 storage classes currently) and "encryption" and then finally "review" option to review and upload.

Note: AS by default objects in s3 bucket are not public. after creating the objects, the link will be private. If you click it it will display "Access denied" in browser.So, we have to then change permission from private to public in "Edit public access settings". Keep in mind, when you simply change permission to "make public" from object level, it gives failure/error response since bucket level is private. so you have to change bucket level to public. And it means that bucket can be public because objects within it are still private, you have to now click "make public" from object level (i.e click/select on object file, then click "Actions" and click "Make public". 

Thats it now 😄 for s3.

### **Lets look at Exam Tips:**
***

1. Buckets are universal name space.
2. Upload an object to s3 receive a HTTP 200 code i.e 100% successful response in UI.
3. Types of storage classes are S3 standard, S3 - IA, s3 onezone - IA, S3 reduced redundancy storage, glacier, and intelligent_tiering.
4. Metadata is a set of name-value pairs. You cannot modify object metadata after it is uploaded.
5. Add tags to search, organize and manage access.
6. Protect data at rest by using Amazon S3 master-key or by using AWS KMS master-key.
7. Encryption are of client side and server side encryption (amazon s3 managed keys(SSE-S3), KMS(SSE-KMS), and customer provided keys (SSE-S3))
8. Control access to buckets using either a bucket ACL or using Bucket Policies.
9. By default buckets are private and all objects stored inside them are private.
 
# **S3 Version Control**
***
1. Versioning is present in properties section of bucket
2. Versioning is nothing but Keeping the file changes in bucket even when you delete object.
3. All changes will be recorded and keep it as a file.
4. Deleted objects can be restored back and can also be deleted permanently. 
5. You can put MFA for deleting a object version.
6. It is a great backup tool.
7. Once enabled, versioning cannot be disabled, but can only be suspended.
8. Integrates with lifecycle rules.

# **Cross Region Replication**
***
1. CRR is present in Bucket's management section.
2. CRR does not support delete marker replication, which would prevent any delete actions from replicating.
3. You can do CRR across buckets in different account or same account.
4. CRR cannot be done with in same region.
5. Versioning has to be enabled for both buckets to use CRR.
6. we will set IAM role to replication rule.
7. objects will not be visible automatically replicated in CRR bucket as it is a new and changed object.
8. To view them in CRR bucket, we need to use cmd line tools. Install aws cli from google and go to cmd prompt in windows and terminal for mac users.
9. type "aws configure" and hit enter. It asks for access key id and secret access key. The user should have all administer level access. Then type "aws s3 ls" in terminal and hit enter then u will see buckets. Then, type "aws s3 cp --recursive s3://from_bucket_name s3://to_bucket_name and hit enter. It copies objects to the bucket.
10. you cannot replicate to multiple buckets or use daisy chaining (at this time).

# **lifecycle management, S3-IA & glacier**
***

1. It is like shifting the storage class from one class to other after some days (30 days default) and can applies to current or previous versions.
2. u cant enable "clean up expired object delete markers" if u enable expiration.
3. Can be used in conjunction with versioning i.e with or without versioning turned on.
4. You can also use lifecycle management to permanently delete objects.
5. So keep in mind that to reduce the storage cost, we will be using lifecycle management. 
6. whole lifecycle before deleting the object come now to default of 455 days (30+30+30+365).
7. **These are the actions now possible with life-cycle transition rules:**
a. Transition to Standard IA - Must be at least 30 days after creation.
b.Transition to One-Zone IA - Must be 30 days after creation or last transition.
c. Transition to Glacier - Must be 30 days after the last transition, or can be 1 day after creation.
On Expiration Numbers: the minimum expiration time for a current version of a files is the summation of the transition times +1.

# **Cloudfront CDN overview**
***
A cdn is a system of distributed servers (network) that deliver webpages and other web content to a user based on the geographic locations of the user, origin of webpage and a content delivery server.

Key terminology:
1. Edge location: This is the location where content will be cached. This is separate to an aws region and AZ.
2. Origin: This is the origin of all the files that the cdn will distribute. this can be either an s3 bucket, an ec2 instance, elastic load balancer and route53.
3. distribution: this is the name given the cdn which consists of a collection of edge locations.
4. amazon cloudfront can be used to deliver ur entire website, including dynamic, static, streaming, and interactive content using a global network of edge locations. Requests for ur content are automatically routed to the nearest edge location, so content is delivered with the best possible performance.
5. cloudfront is optimized to work with other amazon web services, like s3, ec2, load balancer and route 53. it also works seamlessly with any non-aws origin server, which stores the original, definitive versions of ur files.
6. web distribution: it is used for websites.
7. RTMP: used for media streaming.
8. edge location is both to read from it and write to it.
9. objects are cached for the life of the TTL (time to live).
10. You can clear the cached objects, but u will be charged.

 



































































 