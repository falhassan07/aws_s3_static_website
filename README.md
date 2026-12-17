# Static Website Hosting Using Amazon S3

## Project Overview 
This is a simple AWWS cloud project that demonstrates how to host a static Website Using Amazon Simple Storaga Service (Amazon S3). 

## Project Objectives 
1. Understanding the basic of Amazon s3. 
2. Create an S3 bucket. 
3. Upload static webiste files.
4. Configure static website hosting. 
5. Configure ACL for your bucket objects. 
6. Access website through an S3 website endpoint. 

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
![Alt text](screenshots%20and%20diagrams%20/s3%20uploaded.png)

## 4. Configure static website hosting.
In this step, we will make our website available on the internet by configuring static website hosting. 

* Go back to your list of buckets and select your bucket created for this project. 
* Choose **Properties** tab. 
* Scroll all the way down to the **Static Website hosting** panel. 
* Choose **Edit**. 
![Alt text](screenshots%20and%20diagrams%20/static_website_hosting.png)
* **Static web hosting:** Choose **Enable**.
* **Hosting type:** Choose **Host a static website**.
* **Index document:** Enter "index.html".
![Alt text](screenshots%20and%20diagrams%20/enable_static_hosting.png)

* Choose **Save changes**. 
* In the **Static website hosting panel**, click on the URL under **Bucket website endpoint**.
 ![Alt text](screenshots%20and%20diagrams%20/static_web_hosting.png)

 * An error! 👀 
 ![Alt text](screenshots%20and%20diagrams%20/403%20error.png)

        The error message we are seeing over here is because the s3 objects (website files) are private.

In the next Steps, we will configure our objects publicly so that we can access our website.  

## 5. Configure ACL for your bucket objects. Making Objects public. 
In this step, we will make use of ACL to make our objects publicly accessible. 

* Go back to your s3 bucket created for this project. 
* Under objects Tab, Select both index.html and styles.css files. 
* Choose **Actions** from your list of options close to **Upload**. ![Alt text](screenshots%20and%20diagrams%20/making_html_public.png)
* Choose **Make public using ACL** from the list of options from the drop down. 
* Choose **Make public**. 
* Once the green banner pops up, choose **Close**. 
![Alt text](screenshots%20and%20diagrams%20/objects%20now%20pubic.png)
* Return back to the webpage with the **403 Forbidden** message. 
* Refresh the page. 
![Alt text](screenshots%20and%20diagrams%20/website%20hostedd.png)
   #### Viola!!! ✅ Website successfully hosted!
