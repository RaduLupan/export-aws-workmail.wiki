# AWS: How to Export Mailbox Content from Amazon WorkMail

## Introduction
Back in 2017, when I started learning about AWS cloud, I discovered the [Amazon WorkMail](https://aws.amazon.com/workmail/) service and decided to take it for a spin. I was aware that the service was not on par with Microsoft Exchange Online but I figured it was close enough and the prospect of saving $2/month was so appealing that I migrated my personal email from Office 365 to Amazon WorkMail. Everything went well, I could still use Outlook on my laptop and my mobile phone so I migrated my wife's mailbox next bringing our family savings in email cost to $4/month!

After four years of using Amazon WorkMail for both personal (myself) and business (my wife is a freelancer) purposes, I am disappointed to say that the service has not improved much. In fact, it's gotten worse! The amount of spam and phishing messages that land on our inboxes every day is beyond annoying, it is actually difficult even for an IT pro to safely navigate through.

Forget about saving $4/month, my wife warned, it is now time to save our marriage! And that's when I started looking into how to export a mailbox out of Amazon WorkMail. The documentation [here]( https://docs.aws.amazon.com/workmail/latest/adminguide/mail-export.html) seemed straight-forward but after going through the whole process I realized that it would be worth writing a tutorial on how to provision those prerequisites with [Terraform](https://learn.hashicorp.com/collections/terraform/aws-get-started) and actually perform the export using [AWS Command Line Interface](https://aws.amazon.com/cli/) (CLI). 

So if you want to export your mailbox out of Amazon WorkMail without paying for [third-party]( https://www.nucleustechnologies.com/export-workmail-to-pst/) tools then this tutorial is for you. 
## Prerequisites
* [Amazon Web Services (AWS) account](http://aws.amazon.com/).
* An Amazon WorkMail [organization](https://docs.aws.amazon.com/workmail/latest/adminguide/add_new_organization.html) with at least one mailbox.
* Terraform 0.14 installed on your computer. Check out HasiCorp [documentation](https://learn.hashicorp.com/terraform/azure/install) on how to install Terraform.
* Git installed on your computer. Check out the [download](https://git-scm.com/downloads) page to get the package for your operating system.

## Step 1 — Clone the [export-aws-workmail](https://github.com/RaduLupan/export-aws-workmail) repository
First things first, open a Terminal window and clone the repository:

```command
git clone https://github.com/RaduLupan/export-aws-workmail.git
```

## Step 2 — Create the S3 bucket for export and the associated resources

The [main.tf](https://github.com/RaduLupan/export-aws-workmail/blob/main/main.tf) configuration creates the following resources:
* 1 x Amazon S3 bucket for exported mailbox content with public access [blocked](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html).
* 1 x symmetric AWS KMS Customer Managed Key (CMK) for encrypting the exported messages at rest.
* 1 x AWS Identity and Access Management (IAM) role with a policy that grants permission to write to the Amazon S3 bucket and encrypt the sent files with the AWS KMS CMK.
* 1 x AWS IAM user with a policy that allows administrator access on the Amazon WorkMail organization (```"workmail:*"```) and [AWS CloudShell](https://aws.amazon.com/cloudshell/) service (```"cloudshell:*"```).

The following inputs are defined in the [variables.tf](https://github.com/RaduLupan/export-aws-workmail/blob/main/variables.tf) file:
* **region**: The AWS region where to deploy the S3 bucket in. Must be in the same region where your Amazon WorkMail organization lives. In my case that's ```us-east-1```.
* **s3_prefix**: Prefix to use for the S3 bucket name. A 12-character random string followed by the region code will be appended to the ```s3_prefix``` to construct the S3 bucket name. Defaults to ```aws-workmail-export```.
* **iam_user**: The name of an existing IAM user with WorkMail and CloudShell admin permissions. If left null a new user will be created. Defaults to null.

Open your favourite text editor, create a file called **terraform.tfvars** and save it in the **export-aws-workmail** folder: 

```terraform-tfvars
region = "us-east-1"
```

You can now proceed with [initializing Terraform](https://www.terraform.io/docs/commands/init.html): 

```command
terraform init
```

Skip the [plan](https://www.terraform.io/docs/commands/plan.html) phase and go straight to apply:

```command
terraform apply
```

Note the ```Outputs``` section displaying the Amazon Resource Numbers (ARNs) for the IAM role and the KMS key along with the S3 bucket name. Record those values as we are going to use them with the CLI commands (I have redacted my AWS account number in the output below, make sure you use your own account number). 

```outputs
Outputs:

iam_role_arn = "arn:aws:iam::<AWS_ACCOUNT>:role/aws-workmail-export-role"
kms_key_arn = "arn:aws:kms:us-east-1:<AWS_ACCOUNT>:key/46ab93ad-5ab6-44c3-a6f9-59578a6938a3"
s3_bucket_name = "aws-workmail-export-lgmyzzngp49c-us-east-1"
```

That's as far as we can go with Terraform, at the time of this writing in April 2021 there is still no [support](https://github.com/hashicorp/terraform-provider-aws/issues/6430) for WorkMail in the AWS provider. We will logon to the AWS console next and use the browser-based CLI to perform the export.

## Step 3 Logon to AWS and set a password for the mail-export-admin IAM user

Logon to your AWS console with as an IAM administrator, select the **IAM** service -> **Users** -> **mail-export-admin**. Click the **Security Credentials** tab -> **Console password** and set a password for this user.

## Step 4 - Get your Amazon WorkMail Organization ID and mailbox ID

Logon to your AWS account as the ```mail-export-admin``` IAM user, select the WorkMail service in the region where your organization is and make a note of your Organization ID. 

My WorkMail organization is in ```us-east-1``` region and the org ID is ```m-530cdcd147ca4e7ab6172a4e95c429b8```.

![aws-workmail-org-1](./images/aws-workmail-org-1.PNG)

Click on the CloudShell icon in the top right corner of your AWS console, and wait for the terminal to launch. 

Run the following commmand to list the users and get the ID of the mailbox you want to export (feed in the value recorded above for the ```--organization-id``` argument)

```command
aws workmail list-users --organization-id m-530cdcd147ca4e7ab6172a4e95c429b8 --no-paginate
```

![aws-cloudshell-1](./images/aws-cloudshell-1.PNG)

My wife's name is Delia and her user ID (entity ID) is ```1e03f25a-39c8-40ce-b61c-794a2fc7b9dd``` so that is the mailbox that we are going to export next.

## Step 5 - Export mailbox content to S3 bucket

Now that we have the IDs of the WorkMail organization and the user we want to export, we can use the [aws workmail start-mailbox-export-job]( https://awscli.amazonaws.com/v2/documentation/api/latest/reference/workmail/start-mailbox-export-job.html) CLI command to start the export job.
We will feed the output values in Step 2 in to the ```--role-arn```, ```--kms-key-arn``` and ```--s3-bucket-name``` arguments respectively and specify a folder name for the ```--s3-prefix``` argument.

```command
aws workmail start-mailbox-export-job \
    --organization-id m-530cdcd147ca4e7ab6172a4e95c429b8 \
    --entity-id 1e03f25a-39c8-40ce-b61c-794a2fc7b9dd \
    --role-arn arn:aws:iam::<AWS_ACCOUNT>:role/aws-workmail-export-role \
    --kms-key-arn arn:aws:kms:us-east-1:<AWS_ACCOUNT>:key/46ab93ad-5ab6-44c3-a6f9-59578a6938a3 \
    --s3-bucket-name aws-workmail-export-lgmyzzngp49c-us-east-1 \
    --s3-prefix delia
```

***
You may have to remove the backslashes and run everything as a single line as CloudShell does not like the multiline commands. 
***

The start-mailbox-export-job command outputs the ID of the job:

```output
{
    "JobId": "be6a1227-7e1f-331e-a9ef-167822d984be"
}
```
You can then feed the ```JobId``` to the [describe-mailbox-export-job](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/workmail/describe-mailbox-export-job.html) command to get the status:

```command
aws workmail describe-mailbox-export-job --organization-id m-530cdcd147ca4e7ab6172a4e95c429b8 --job-id be6a1227-7e1f-331e-a9ef-167822d984be
```

You can see that the job is running and estimated progress is 82% done:
```
[cloudshell-user@ip-10-1-164-179 ~]$ aws workmail describe-mailbox-export-job --organization-id m-530cdcd147ca4e7ab6172a4e95c429b8 --job-id be6a1227-7e1f-331e-a9ef-167822d984be
{
    "EntityId": "1e03f25a-39c8-40ce-b61c-794a2fc7b9dd",
    "RoleArn": "arn:aws:iam::<AWS_ACCOUNT>:role/aws-workmail-export-role",
    "KmsKeyArn": "arn:aws:kms:us-east-1:<AWS_ACCOUNT>:key/46ab93ad-5ab6-44c3-a6f9-59578a6938a3",
    "S3BucketName": "aws-workmail-export-lgmyzzngp49c-us-east-1",
    "S3Prefix": "delia",
    "S3Path": "delia/1e03f25a-39c8-40ce-b61c-794a2fc7b9dd-1618161711-be6a1227-7e1f-331e-a9ef-167822d984be.zip",
    "EstimatedProgress": 82,
    "State": "RUNNING",
    "StartTime": "2021-04-11T17:21:51.010000+00:00"
}
```

After 33 minutes, my wife's mailbox (7.5GB in size) completed the export:

```
[cloudshell-user@ip-10-1-164-179 ~]$ aws workmail describe-mailbox-export-job --organization-id m-530cdcd147ca4e7ab6172a4e95c429b8 --job-id be6a1227-7e1f-331e-a9ef-167822d984be
{
    "EntityId": "1e03f25a-39c8-40ce-b61c-794a2fc7b9dd",
    "RoleArn": "arn:aws:iam::<AWS_ACCOUNT>:role/aws-workmail-export-role",
    "KmsKeyArn": "arn:aws:kms:us-east-1:<AWS_ACCOUNT>:key/46ab93ad-5ab6-44c3-a6f9-59578a6938a3",
    "S3BucketName": "aws-workmail-export-lgmyzzngp49c-us-east-1",
    "S3Prefix": "delia",
    "S3Path": "delia/1e03f25a-39c8-40ce-b61c-794a2fc7b9dd-1618161711-be6a1227-7e1f-331e-a9ef-167822d984be.zip",
    "EstimatedProgress": 0,
    "State": "COMPLETED",
    "StartTime": "2021-04-11T17:21:51.010000+00:00",
    "EndTime": "2021-04-11T17:50:26.658000+00:00"
}
[cloudshell-user@ip-10-1-164-179 ~]$ 
```
Check the S3 bucket and note the .zip archive that contains the exported mailbox content in the folder that you specified (which is ```delia``` in my case):

![aws-s3-1](./images/aws-s3-1.PNG)

## Step 6 - Import .eml messages into Outlook

Download the .zip file from S3, in my case, ```1e03f25a-39c8-40ce-b61c-794a2fc7b9dd-1618161711-be6a1227-7e1f-331e-a9ef-167822d984be.zip``` rename it and extract the content into a folder.

Note the subfolders corresponding to your Inbox, Sent Items, Deleted Items, etc. where your messages reside in .eml format.
In my case, after having migrated my wife's email to Office 365, I needed a way to import those .eml messages into Outlook. I used the ```import-eml.vbs``` script that I had found [here](https://www.howto-outlook.com/howto/import-eml-files.htm) which did a pretty good job.

With your Outlook open, run the ```import-eml.vbs``` script and point to the folder containing the .eml messages that you want to import. Then select the destination folder in your Outlook that your messages will go to. 

![import-eml-1](./images/import-eml-1.PNG)

With my wife's mailbox being almost 7.5GB in size, I had to run the script multiple times as it kept crashing at times but being that I only needed to do one mailbox it was not too bad. 

That's it, now my wife's new mailbox lives happily in Office 365 and she got her old messages back. I can safely delete her user in my Amazon WorkMail organization.

## Conclusion

In this tutorial, I have shown how to export a mailbox from an Amazon WorkMail organization. Terraform came to the rescue for provisioning the prerequisites which if done manually could have been challenging (it definitely was challenging for me when I did the manual test, it took me some time to get the IAM permissions right). The export itself was done via AWS CLI  and I used CloudShell, the browser-based terminal, to run the CLI commands. Finally, I showed you how you can import the .eml messages into Outlook using an old-fashion [VB script](https://www.howto-outlook.com/howto/import-eml-files.htm).

I hope you find this useful and want to thank you for your time.

Radu Lupan