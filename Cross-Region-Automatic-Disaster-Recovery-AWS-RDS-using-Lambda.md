# Step 1: Creating Amazon SNS topics

Start off by creating two Amazon SNS topics that you can then use to subscribe to specific Amazon RDS events.

Make sure that you are in the Region in which your primary database is located.
Create an Amazon SNS topic named `DB_Snapshot_initiated_primary_region` and a second topic named `DB_availability_error_primary_region`.

![SNSDashboard](https://github.com/khihouston/AWS_Lambda/blob/master/images/SNSDashboard.jpg)

## Step 2: Enabling Amazon RDS event notifications

Now it’s time to enable Amazon RDS event notifications. We are interested in backup events and availability events that relate to the operational status of the primary DB.

The following screenshot illustrates how to select specific events for your Amazon RDS instance. Make sure that you use the topics created under step 1 to subscribe to the availability and backup event categories for your specific DB instance.


![CreateEventSubscription](https://github.com/khihouston/AWS_Lambda/blob/master/images/CreateEventSubscription.jpg)

> Note: You can choose the DR event from any of the existing Amazon RDS event notifications to trigger your DR. In this example, we chose this event as a trigger to simulate the DR event. This event is generally fired when Amazon RDS can’t resolve an issue with a database automatically


## Step 3: Creating Lambda functions

Use below code link to create a role with sufficient IAM permissions to start, copy, and restore Amazon RDS snapshots

[Click here for code iam_rds.json](https://github.com/khihouston/AWS_Lambda/blob/master/iam/iam_rds.json)

## Step 4: Initiating snapshot creation

The next step is to deploy the Lambda functions to facilitate the invocation of snapshot creation, snapshot copying, and snapshot restoration in Region 2. This specific deployment uses Python 2.7 as the language for the Lambda functions.

[Click here for code snapshot_creation.py](https://github.com/khihouston/AWS_Lambda/blob/master/lambdafunctions/RDS%20failover/snapshot_creation.py)


## Step 5: Copying the snapshot to the DR Region.

Next, you create a Lambda function to copy the newly created snapshot to Region 2. In this step, you follow the same configuration settings as in the previous Lambda function and use the same language (Python 2.7), in addition to selecting the same settings for the Lambda role.

[Click here for code copy_snapshot.py](https://github.com/khihouston/AWS_Lambda/blob/master/lambdafunctions/RDS%20failover/copy_snapshot.py)

## Step 6: Restoring the snapshot in the DR Region in case of failure

Next, you have to deploy the restore Lambda function to create a DB that is based on the snapshot that was copied from Region 1 to Region 2. You can deploy this function in the DR Region since Amazon SNS topics can be used to trigger Lambda functions in other Regions.

[Click here for code resotring_snapshot.py](https://github.com/khihouston/AWS_Lambda/blob/master/lambdafunctions/RDS%20failover/resotring_snapshot.py)

## Step 7: Scheduling snapshot creation

Finally, specify a schedule for your recurring snapshot creation.

As expected, databases that are relatively large may require additional time to create a snapshot and to copy that snapshot to the second Region. To execute the initial snapshot creation Lambda function on a recurring schedule, you can use CloudWatch Events. The following is an example of setting up a recurring schedule for every four hours to invoke the snapshot creation Lambda function (OrclCreateSnapshot).

Create rule

![CreateRule](https://github.com/khihouston/AWS_Lambda/blob/master/images/CreateRule1.jpg)


## Step 8: Deleting old snapshots

If you want to keep only a certain number of snapshots within each Region, you can use the following Lambda function to delete old snapshots based on your retention requirements. This example deletes snapshots that are older than six days.

[Click here for code pruning_snapshot.py](https://github.com/khihouston/AWS_Lambda/blob/master/lambdafunctions/RDS%20failover/pruning_snapshot.py)