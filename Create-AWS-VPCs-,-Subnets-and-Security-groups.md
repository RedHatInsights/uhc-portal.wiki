## Goal
Set up custom AWS VPCs, subnets, and security groups to support development and testing activities.

## Create VPC ([ROSA documentation](https://docs.openshift.com/rosa/rosa_planning/rosa-sts-aws-prereqs.html#rosa-vpc_rosa-sts-aws-prereqs))
* Goto https://your-region.console.aws.amazon.com/vpc/home
* Click “Create VPC” On the VPC settings, we could set the parameters as follows:
> 1. Resources to create: 'VPC and more'
> 1. Name: vpc-name 
> 1. Number of availability zones: 2
> 1. Number of public subnets: 2
> 1. Number of private subnets: 2
> 1. Nat gateways: in 1 AZ
> 1. Keep all other settings at their default values, unless there is a specific requirement to modify them.
* Click on 'Create VPC'
* Wait for VPC to create successfully.

## List the VPCs

* Goto https://your-region.aws.amazon.com/vpcconsole/home?region=your-region#vpcs
* Input VPC name or tag or id etc in search field and search.

## Create security groups
* Go to https://your-region.console.aws.amazon.com/vpcconsole/home?region=your-region#SecurityGroups
* Click on "Create security group."
> * Enter a name for the security group.
> * Provide a relevant description.
> * Select the appropriate VPC.
> * Add inbound and outbound rules as per your requirements. If there are no specific requirements, you may leave the default settings.
* Click on "Create security group"


