## Snapshot Cleanup Lambda with Terraform

This project deploys an AWS Lambda function, alongside with VPC, Subnet and IAM Role for Lambda to automatically delete EC2 snapshots older than one year. Terraform was preferred over CloudFormation because describing these instance is much more concise and straight forward as compared to describing these same resources using AWS CloudFormation Syntax/Yaml Files.

## Table of Contents

1. Prerequisites(#prerequisites)
2. AWS IAM Permissions(#aws-iam-permissions)
3. Setup AWS Credentials(#setup-aws-credentials)
4. Package the Lambda Function(#package-the-lambda-function)
5. Terraform Deployment(#terraform-deployment)
6. Verify Lambda Execution(#verify-lambda-execution)
7. Architecture Overview(#architecture-overview)

## Prerequisites

Before running this project, make sure you have the following installed:

- Terraform(https://www.terraform.io/downloads) (v1.5 or newer recommended)
- Python 3.11(https://www.python.org/downloads/) (for local testing)
- AWS CLI v2 (for credentials verification)

## AWS IAM Permissions

The user deploying this project should have **sufficient IAM permissions** to create the following:

1. **VPC resources**

- `ec2:CreateVpc`
- `ec2:CreateSubnet`
- `ec2:CreateSecurityGroup`

2. **IAM roles and policies**

- `iam:CreateRole`
- `iam:PutRolePolicy`
- `iam:AttachRolePolicy`

3. **Lambda function**

- `lambda:CreateFunction`
- `lambda:UpdateFunctionCode`
- `lambda:AddPermission`

4. **CloudWatch / EventBridge**

`events:PutRule`  
`events:PutTargets`  
`events:DescribeRule`

5. **EC2 snapshot permissions for the Lambda**  
   (granted via the Lambda’s IAM role)

- `ec2:DescribeSnapshots`
- `ec2:DeleteSnapshot`
- `logs:CreateLogGroup`
- `logs:CreateLogStream`
- `logs:PutLogEvents`

Note: The Lambda IAM role policy uses `Resource = "*"`, but the Lambda can only affect snapshots in the region it runs in.

## Setup AWS Credentials

Terraform and Lambda require AWS credentials to interact with your account.

1. Create an IAM user with **programmatic access** and attach the permissions above.
2. Configure credentials locally:

aws configure and configure the credentials appropriately, or, create a file using touch/New-Item at \~/.aws/credentials and configure with the details below...

[default]
aws_access_key_id = YOUR_ACCESS_KEY_ID
aws_secret_access_key = YOUR_SECRET_ACCESS_KEY
region = us-east-1

## Terraform Deployment

Navigate to the Terraform folder (where your .tf files are):

Initialize Terraform: terraform init
Preview the deployment: terraform plan
Apply the infrastructure: terraform apply

Terraform will create:
VPC with a private subnet
Security group for Lambda
IAM role + policy for Lambda
Lambda function deployed with the code zip
CloudWatch EventBridge rule to trigger Lambda daily

## Updating the Lambda code in the future:

To update the functionality, you would make the appropriate changes to the lambda_function.py file, and then you would rezip the file to lambda_function.zip

Then you would rerun terraform apply.

Terraform will detect the change via source code hash and update the Lambda function automatically.

## Verifying Lambda Execution

Go to AWS CloudWatch Logs:
Log group: /aws/lambda/snapshot-cleanup
You will see entries like:

Deleting snapshot: snap-xxxxxxxxxxx
Check the Lambda console:
Verify the function runs successfully
Check the “Last modified” timestamp matches your latest deployment

## Architecture Overview

VPC → isolates Lambda function in private subnet
Security Group → allows outbound access to call EC2 API
IAM Role → allows Lambda to delete snapshots and write logs
Lambda Function → Python 3.11 code deletes snapshots older than 1 year
CloudWatch / EventBridge → triggers Lambda once per day at midnight

## Notes/Assumptions.

All resources are deployed in us-east-1. Change the provider region to use a different region.
Lambda function will only delete snapshots in its execution region.
Private subnet Lambda assumes outbound access to AWS APIs (via NAT Gateway or VPC Endpoint). We don't create the Gateway here because we assume an IGW has already been configured for other VPCs
