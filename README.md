# Static Website Hosting Using Amazon S3

## Project Overview 
This is a simple AWWS cloud project that demonstrates how to host a static Website Using Amazon Simple Storaga Service (Amazon S3). 

## Project Objectives 
1. Understanding the basic of Amazon s3. 
2. Create an S3 bucket. 
3. Upload static webiste files.
4. Configure static website hosting. 
5. Configure ACL for your bucket objects.
6. Configure bucket permissions. 
7. Access website through an S3 website endpoint. 

## Project Architecture 
![Alt text](screenshots%20and%20diagrams%20/S3_static_architectiure.drawio.png)

## Expected Outcome 
![outcome](screenshots%20and%20diagrams%20/website%20hostedd.png)

## Tools and Services Used 
1. AWS Account 
2. AWS Management Console 
3. Amazon S3 

# Implementation Steps
## 1. Create and login to your AWS account 
## 2. Create a bucket in Amazon S3
* Open Amazon s3 
![Alt text](screenshots%20and%20diagrams%20/S3%20CONSOLE%20SEARCCH.png)
* Select Aws Region Closest to you. This can be found in the top right corner of your AWS Management Console; right next to your name.  
![Alt text](screenshots%20and%20diagrams%20/region_selection.png)
* Select S3  and click on Create Bucket
![Alt text](screenshots%20and%20diagrams%20/create_bucket.png)
* For bucket name; type in a unique bucket name. It can be any name
* For Object Ownership, choose ACLs enabled. ![Alt text](screenshots%20and%20diagrams%20/object_ownership.png)
Select "Bucket owner preferred" below Object ownership
* Uncheck the box for "Block all public access". This is will block your bucket objects from being accessed publicly. We will later use ACLs to handle public access. 
![Alt text](screenshots%20and%20diagrams%20/block_public%20Access_for_bucket.png)
Check the box that says “I acknowledge that the current settings might result in this bucket and the objects within becoming public.”
* For bucket versioning, choose Enable. 
![Alt text](screenshots%20and%20diagrams%20/bucket_versioning%20.png)
* Finally Click "Create Bucket". ![Alt text](screenshots%20and%20diagrams%20/s3%20bucket%20created%20.png)

## 3. Upload Website Files to S3 bucket. 
* In the bucket section, choose the name of your new S3 bucket. 
* Under the object tab. 
* Choose **Upload**.
* Choose **Add files**.
* Select website files you want to upload (html.css and styles.css)
* Select **Upload** in the AWS console to upload files. 
![Alt text](screenshots%20and%20diagrams%20/upload%20files%20to%20s3.png)
* After a successful upload, you will get a notification. Click **close**. 
