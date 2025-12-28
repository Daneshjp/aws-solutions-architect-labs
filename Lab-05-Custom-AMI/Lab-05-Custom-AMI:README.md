Lab 5 – Creating and Using a Custom AMI
🎯 Objective

To create a custom Amazon Machine Image (AMI) from an existing EC2 instance and use it to launch new instances. This lab demonstrates how AMIs capture instance configuration and are used for repeatable deployments.

🧱 AWS Services Used

Amazon EC2

Amazon Machine Image (AMI)

Amazon EBS (Snapshots)

🧪 What Was Implemented

Launched an Amazon Linux EC2 instance

Verified instance was running and reachable

Created a custom AMI from the EC2 instance

Verified AMI status changed to Available

Launched a new EC2 instance using the custom AMI

📸 Evidence (Screenshots)

Screenshots captured and stored in the screenshots/ folder:

EC2 instance running

AMI creation process

AMI available state

Instance launched from custom AMI

🧠 Key Learnings

AMIs are not created automatically when launching EC2 instances

AMIs consist of:

Instance configuration

Root volume snapshot(s)

Custom AMIs are essential for:

Scaling

Standardized builds

Disaster recovery

⚠️ Important Notes

Deleting an AMI also deletes its associated snapshots

Any resources referencing a deleted AMI (Launch Templates, Auto Scaling Groups) will fail

✅ Lab Status

Completed successfully