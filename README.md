# AWS infrastructure with Terraform

Terraform configuration for a small AWS environment: a VPC with public and private
subnets, EC2 instances in both, a public Application Load Balancer in front of the public
instances, an internal load balancer in front of the private ones, and Terraform state in
S3 with DynamoDB state locking.

## What it builds

- VPC with public and private subnets
- EC2 instances in both subnets
- Public ALB routing to the public instances
- Internal load balancer routing to the private instances
- Remote state in an S3 bucket, locked with a DynamoDB table
- Instances provisioned with `remote-exec` and `local-exec`, serving a page behind Apache

## Layout

    main.tf  provider.tf  backend.tf  variables.tf  output.tf
    modules/network  modules/subnet  modules/instance  modules/loadbalancer
    web1/  web2/     # pages served by the instances

## Usage

    terraform init
    terraform plan
    terraform apply
    terraform destroy

The S3 bucket and DynamoDB table for the backend are created by hand before the first
`terraform init`.

## Notes

A lab project for practising infrastructure as code. Not intended for production.
