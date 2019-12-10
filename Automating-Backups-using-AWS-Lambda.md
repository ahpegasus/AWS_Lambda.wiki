# Guide to setup AWS Automated Backup.


## Setup IAM Permissions

* Go to Services, IAM, Create a new Role
* Write the name (ebs-lambda-worker)
* Select AWS Lambda
* Don’t select any policy, click Next, and Create Role.
* Select the new role, and click Create Role Policy
* Go to Custom Policy, click Select

Write a Policy Name, (snapshot-policy), and paste the content of the following gist.
https://raw.githubusercontent.com/khihouston/AWS_Lambda/master/iam/iam_role.json

> What we’ve just done is allowing this role to Create/Delete Snapshots, Create tags and modify snapshots attributes. Also we have allowed permissions to Describe EC2 instances and view logs in Cloudwatch



## Create Lambda Backup Function to Backup

## Steps to create the function:

* Go to Services, Lambda, and click Create a Lambda Function
* Skip the blueprint screen
* Write a name for it (ebs-backup-worker)
* Select Python 2.7 as a Runtime option
* Paste the code below
* Select the previously created IAM role (ebs-lambda-worker)
* Click Next and Create Function

Use the code below in link to make your function
https://raw.githubusercontent.com/khihouston/AWS_Lambda/master/lambdafunctions/Automating%20Backups%20using%20AWS%20Lambda/backupvolume.py




## Create Lambda Prune Snapshot Function


Using the same steps as before, create the function (ebs-backup-prune)

Use the following code:
https://raw.githubusercontent.com/khihouston/AWS_Lambda/master/lambdafunctions/Automating%20Backups%20using%20AWS%20Lambda/prunevolume.py


> So, you now have 2 working functions that will backup ebs volumes into snapshots and remove those when “DeleteOn” specifies. Now is time to automate using the Event sources feature from Lambda.


## Schedule our Functions

We need to run at least once a day both. For doing that, we need to:

* Go to Services, Lambda, click on the function name
* Click on Event sources
* Click on Add event source
* Select Scheduled Event
* Type Name: backup-daily or remove-daily based on the function you are scheduling
* Schedule expression: rate(1 day)
* Click Submit