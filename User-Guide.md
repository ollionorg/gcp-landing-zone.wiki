# Purpose
This user guide provides a detailed overview of the process of creating an AWS landing zone. It helps in understanding the steps required to deploy the AWS landing zone as per the below functional architecture.

![Landing Zone v2 - Reference Architecture - v2 Functional](https://github.com/ollionorg/gcifi-lz/assets/1748304/8328619f-b8ce-4430-bac2-c54de19d381a)

# Intended users
This guide is written for a Dev(Sec)Ops engineer who will be performing an installation and maintenance of the landing zone.  The guide may also be useful for Business Security and Compliance users who are seeking to understand how the Landing Zone adds to their overall compliance posture.

# Assumption
* The client operates in a highly regulated industry

# Terminology
* The deployer - the engineer deploying the landing zone using this user guide
* The approver - somebody with an authority to approve requested action

# Prerequisites

## Software
* [Google Cloud SDK v319.0.0 or later](https://cloud.google.com/sdk/docs/install)
* [Terraform v1.0.9 or later](https://developer.hashicorp.com/terraform/install)
* Project Access

> **_NOTE:_** Consistency in Terraform version is crucial to avoid state lock errors

## GCP Infrastructure
* [Google Cloud Organization](https://cloud.google.com/resource-manager/docs/creating-managing-organization)
* [Billing](https://cloud.google.com/billing/docs/how-to/manage-billing-account). Remember to note **billing ID** and **increase the quota for associating projects to 50**.
* Authentication
* Permissions
* Service Accounts. Ensure GitHub Actions and Cloud Build service accounts are added to the group_org_admins.

For a detailed setup, refer to the [organization bootstrap module documentation](https://github.com/terraform-google-modules/terraform-google-bootstrap).

# Change Log

# Getting Started
The installation part consists of seven stages:
Bootstrap
1. Organisation setup
2. Environment setup
3. Network setup
4. Project setup
5. Application setup
6. Continuous compliance setup

# Repository Hierarchy
To maintain organization and facilitate navigation, this repository is structured as follows:
```
repo:
|- 0-bootstrap
   |- <terraform_code>
|- 1-org
   |- <terraform_code>
|- 2-env
   |- <terraform_code>
|- 3-networks
   |- <terraform_code>
|- 4-projects
   |- <terraform_code>
|- 5-app-infra
   |- <terraform_code>
|- 6-anthos
   |- <application_manifests>   
|- kcc
   |- <terraform_code>
   |- <resource_manifests>
|- modules
   |- <terraform_module_folder_1>
   |- <terraform_module_folder_2>
```

# Operational Manual

## How can I modify different Landing Zone compartments?


## How can I deploy my workload into the Landing Zone?

# FAQ

## How much does it costs to run the landing zone per month?

## How compliant your landing zone to well-known best practices?

## I’m stuck during the installation! How can help me?
Don’t worry, we are always ready to lend you a hand! Send us an email at [lzhelp@ollion.com](mailto:lzhelp@ollion.com) with your problem and our support team will reach out to you shortly.

## I spot a major bug! How can advice me on this?
Obviously! If you would like to fix the landing zone your self, please submit a pull request into the landing zone repository. Otherwise, please email to the [lzadmin@ollion.com](mailto:lzadmin@ollion.com) with the detailed problem description.

## Is it necessary to use GitHub as a VCS?
The system has a set of connectors for the other VCS system, but an additional configuration has to be made.

## What's a lead time to deploy the landing zone to my account?

# Troubleshooting
Please, describe the problem clearly and send an email to [lzhelp@ollion.com](mailto:lzhelp@ollion.com).

# Known Bugs
There is no known bug so far, but you’ll be able to raise a bug in our public repository.

# How to report a bug?
To report a bug, please [create an issue](https://github.com/cldcvr/gcifi-lz/issues) in GitHub repository. Depends on the bug type, please use appropriate label:
![Screenshot 2022-09-02 at 1 40 42 PM (1)](https://github.com/ollionorg/gcifi-lz/assets/1748304/7293fa67-a4db-4285-8feb-1229228cdcd4)

Please, spend some time in writing a good problem statement and clear title. The well written description will drastically increase chance for the issue to be picked and fixed. Here is a [good article](https://medium.com/nyc-planning-digital/writing-a-proper-github-issue-97427d62a20f) on how to write a good GitHub issue.

# Point of contact
* Ramneek Khurana, Google Singapore, Customer Success Engineer
* Yang Kai Loo, Google Singapore, Customer Solutions Consultant Intern
* Brendon Byrne, CloudCover, Head of Solution Architecture
* Aditya Khowala, CloudCover, DevSecOps Engineer
* Alexander Makarov, CloudCover, Senior Solution Architect
* Aman Singh, CloudCover, DevOps Engineer
* Fahad Khan, CloudCover, DevOps Engineer 
* Kishor Dhenge, CloudCover, Associate Project Manager kishor@cldcvr.com
* Vimal Malinc, CloudCover, UI/UX Designer
* Sachi Dubey, CloudCover, Project Manager
* Sanket Nadkarni, CloudCover, DevOps Engineer
* Sachin Ghait, CloudCover, Senior Software Developer
* Tridev Chawda, CloudCover, Lead DevOps Engineer
* Varun Chandak, CloudCover, Lead DevOps Engineer
* Vivek Yadav, CloudCover, Software Developer

# References
* [GCP Enterprise foundations blueprint](https://cloud.google.com/architecture/security-foundations)
