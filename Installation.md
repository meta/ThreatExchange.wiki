# Quick install guide

Before you can use HMA, you need to deploy the system to your cloud. The installation will provision AWS resources necessary for running HMA and will provide you with a URL to the user interface.

## Step 0: Installing dependencies

HMA uses several packages that you must install before you can deploy HMA:

1. [aws cli](https://aws.amazon.com/cli/)
2. [jq cli](https://stedolan.github.io/jq/)
3. [terraform cli](https://www.terraform.io/downloads.html)
4. [Docker](https://www.docker.com/)

TODO: Create an ECR repository if it is not possible to use public docker images for lambdas.

## Step 1: Clone this repo:
There are [several ways to clone a repo](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository-from-github/cloning-a-repository). The easiest is to, using the command line navigate to the location you'd like to install HMA and run
```$ git clone git@github.com:facebook/ThreatExchange.git```

## Step 2: CD into the repo and into the `hasher-matcher-actioner` directory
```$ cd ThreatExchange/hasher-matcher-actioner```

## Step 3: Make a Docker image and deploy to HMA
Run the following commands:
```bash
# Before doing this step, make sure to configure the aws cli with `aws configure`
$ make dev_create_configs  # Will populate a terraform.tfvars backend.tf with default names
# Optional: edit terraform.tfvars backend.tf to your preference for names of services
$ make docker  # Will build the image from the local copy of the repo
$ make dev_create_instance  # This will upload docker to AWS and then start the instance
# At this point, you can interact with the service
$ make dev_destroy_instance  # This will wipe your instance completely, leaving no resources on the cloud
```

## Step 3: Set up configuration
You will need to create a file `terraform/terraform.tfvars`. You can build off the example file `terraform/terraform.tfvars.example`. Not all fields in the example are required. The the only reuire
```
prefix = # ENVIRONMENT_PREFIX
organization = # a name or acronym for your organization (use only lower case alpha a-z, and, optionally, hyphens)
log_retention_in_days = # DAYS to retain logs
include_cloudfront_distribution = true
te_api_token = "<threat-exchange-api-token>"
collab_file = "collabs_example.json"
use_shared_user_pool = false # if true, run terraform apply from /authentication-shared terraform and use its outputs for webapp_and_api_shared_user_pool_id and webapp_and_api_shared_user_pool_client_id
webapp_and_api_shared_user_pool_id = # output when terraform apply is run from /authentication-shared directory
webapp_and_api_shared_user_pool_client_id = # output when terraform apply is run from /authentication-shared directory
```



## Configuration

Before you terraform your HMA deployment, there are a few configuration files you need to adjust.