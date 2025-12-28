Lab 6 – EC2 Launch Templates
🎯 Objective

To create and use an EC2 Launch Template for standardized instance launches, and to understand how Launch Templates depend on AMIs and versioning.

🧱 AWS Services Used

Amazon EC2

Launch Templates

Amazon Machine Image (AMI)

🧪 What Was Implemented

Created a Launch Template from an existing EC2 configuration

Defined:

Instance type

Key pair

Security group

AMI

Used the Launch Template to launch an EC2 instance

❌ Issue Encountered (Real-World Scenario)

After completing Lab 5, the custom AMI was deleted (along with its snapshot).

This caused:

Launch Template to reference a non-existent AMI

Instance launch failures with the error:

“An AMI is required”

This issue appeared even though:

The Launch Template UI showed “Template or default value”

No AMI selection option was visible during launch

🔍 Root Cause Analysis

Launch Templates store a fixed AMI ID

Deleting an AMI breaks:

Launch Templates

Auto Scaling Groups

The default template version still referenced the deleted AMI

🛠️ Resolution Steps (Correct Fix)

Created a new valid AMI from a working EC2 instance

Created a new Launch Template version with the valid AMI

Set the new version as the default

Successfully launched an EC2 instance using the updated template

No existing resources were deleted.

📸 Evidence (Screenshots)

Screenshots stored in screenshots/:

Launch Template versions (broken vs fixed)

AMI missing error

New template version with valid AMI

Successful instance launch

🧠 Key Learnings

Launch Templates are versioned and immutable

AMI deletion is a breaking change

Best practice:

Never modify old versions

Always create a new version

Explicitly manage default versions

🏗️ Real-World Relevance

This scenario closely mirrors production failures in:

Auto Scaling environments

Blue/Green deployments

Golden AMI pipelines

Understanding this lifecycle is critical for AWS Solutions Architects and DevOps engineers.

✅ Lab Status

Completed successfully (with troubleshooting and recovery)