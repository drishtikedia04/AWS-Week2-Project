# AWS Week 2: Infrastructure & Security Setup

## Project Overview
This project demonstrates the creation of a custom Virtual Private Cloud (VPC), provisioning an EC2 instance with an attached EBS volume, 
and securely granting that instance access to an S3 bucket using IAM Roles.

## Resources Created
* VPC: Custom VPC (10.0.0.0/16) with 1 Public Subnet and an attached Internet Gateway.
* EC2 & EBS: Amazon Linux 2023 instance (`t3.micro`) running an Apache Web Server, backed by an 8GB gp3 EBS root volume.
* IAM: Created `EC2-S3-Access-Role` with `AmazonS3FullAccess` to adhere to the principle of least privilege securely.
* S3: Standard S3 bucket for object storage named `week2-project-drishti`.

## Commands Executed
# Update the server packages
sudo yum update -y

# Install and start an Apache Web Server
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
# Create a test file
echo "Mentor Review: Task successfully completed!" > my-submission.txt
# Upload the file to S3 using the AWS CLI 
aws s3 cp my-submission.txt s3://week2-project-drishti/
# List the contents of the S3 bucket to prove successful upload
aws s3 ls s3://week2-project-drishti/

## Screenshots
VPC Architecture: [See image (3).png in repo]
EC2 Details: [See image (2).png in repo]
S3 Bucket Creation: [See image (1).png in repo]
CLI S3 Upload Success: [See image.png in repo]

## Troubleshooting Notes
Issue 1 - SSH Typo: Initially, I experienced a "Permission denied" error when trying to SSH into the EC2 instance.
Resolution: I realized the default username had a typo (ec2-use instead of ec2-user). Correcting the username allowed the .pem key to authenticate successfully.
Issue 2 - AWS CLI Formatting: When attempting the aws s3 cp command, I received an "Invalid bucket name" error.
Resolution: I discovered that pressing Enter mid-command caused the terminal to break the command into two separate lines. Running the entire command on a single, continuous line fixed the issue and successfully uploaded the file.
