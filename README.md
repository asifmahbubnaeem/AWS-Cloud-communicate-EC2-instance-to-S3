<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Access S3 from a VPC

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-s3)

**Author:** asif naeem  
**Email:** asifnaim0123@gmail.com

---

## Access S3 from a VPC

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-s3_3e1e79a2)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC is a service that lets us provision a logically isolated section of the AWS Cloud where we can launch AWS resources in a virtual network that we define. Think of it as our own private, isolated network within AWS.
It is useful because it gives us a complete isolation which gives us an increased layer of security along with a full control over the network traffic and resources.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to creeate an EC2 instance and communicate from this to an S3 bucket.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was full of so many stuff to learn.

### This project took me...

This project took me around one hour and forty-five minutes.

---

## In the first part of my project...

### Step 1 - Architecture set up

In this step, I will 1. Create a VPC from scratch! & 2. Launch an EC2 instance into our VPC.

### Step 2 - Connect to my EC2 instance

In this step, I will Connect directly to my EC2 instance.

### Step 3 - Set up access keys

In this step, I will give my EC2 instance access to my AWS environment.

---

## Architecture set up

I started my project by launching an EC2 instance with 1 public subnet and 0 private subnet.

I also set up S3 bucket and created access key to access S3 bucket from EC2 instance.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-s3_4334d777)

---

## Running CLI commands

AWS CLI is a special kind of software that lets us access & control AWS services directly from our computer terminal. I have access to AWS CLI because I have created an EC2 instance, and the EC2 instance already have installed AWS CLI, but we can also install it in our local computer.




The first command I ran was
aws s3 ls
 This command is used to show the list of Amazon S3 buckets.

The second command I ran was
aws configure
This command is used to set up our credentials for the AWS CLI.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-s3_e7fa8776)

---

## Access keys

### Credentials

To set up my EC2 instance to interact with my AWS environment, I configured the access key and secret along with providing other info like the region code. Now I have access to run commands that would interact with AWS services.

Access keys are like credentials that is required to access for conducting some action/execution.

Secret access keys are like passwords that pair with our access key ID(username). We need both the AWS services. Secret is like a keyword, anyone who has this can access our AWS account.

### Best practice

Although I'm using access keys in this project, a best practice alternative is to use as follows:
a. AWS Cloudshell
b. AWS CLI V2

---

## In the second part of my project...

### Step 4 - Set up an S3 bucket

In this step, I will launch a bucket in Amazon S3, because we want to access it from our EC2 instance.

### Step 5 - Connecting to my S3 bucket

In this step, I will a. head back to my EC2 instance & b.get my EC2 instance to interact with my new S3 bucket

---

## Connecting to my S3 bucket

The first command I ran was
aws s3 ls
 This command is used to show the list of Amazon S3 buckets.

When I ran the command 
aws s3 ls
again, 

the terminal responded with the list of s3 buckets, in my case showing the single s3 bucket 
nextwork-vpc-project-asifmahbubnaeem
This indicated our aws key configuration is successful and now we can cmmunicate out S3 bucket from our EC2 instance.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-s3_4334d778)

---

## Connecting to my S3 bucket

Another CLI command I ran was

aws s3 ls s3://nextwork-vpc-project-asifmahbubnaeem which returned the uploaded list of files in the S3 bucket that I have done previously.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-s3_4334d779)

---

## Uploading objects to S3

To upload a new file to my bucket, I first ran the command 

touch /tmp/test.txt

 This command creates an empty file to /tmp directory of our EC2 instance with a name test.txt.

The second command I ran was
aws s3 cp /tmp/test.txt s3://nextwork-vpc-project-asifmahbubnaeem
This command will upload the empty test.txt file to our S3 bucket.

The third command I ran was
aws s3 ls s3://nextwork-vpc-project-asifmahbubnaeem
which validated that the new file test.txt is uploaded to the S3 bucket successfully.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-s3_3e1e79a2)

---

---
