# Quick install guide

Before you can use HMA, you need to deploy the system to your cloud. The installation will provision AWS resources necessary for running HMA and will provide you with a URL to the user interface.

## Step 0: Installing dependencies

HMA uses several packages that you must install before you can deploy HMA:

1. [aws cli](https://aws.amazon.com/cli/)
2. [jq cli](https://stedolan.github.io/jq/)
3. [terraform cli](https://www.terraform.io/downloads.html)
4. [Docker](https://www.docker.com/)

TODO: Create an ECR repository if it is not possible to use public docker images for lambdas.

## Step 1: Clone this repo
There are [several ways to clone a repo](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository-from-github/cloning-a-repository). The easiest is to, using the command line navigate to the location you'd like to install HMA and run
```$ git clone git@github.com:facebook/ThreatExchange.git```

## Step 2: CD into the repo and into the `hasher-matcher-actioner` directory
```$ cd ThreatExchange/hasher-matcher-actioner```

## Step 3: Make a Docker image and deploy to HMA
First, make sure you have configured the aws cli by running `aws configure`. Then run the following commands:
```bash
$ make docker  # Will build the image from the local copy of the repo
$ make dev_create_instance
```
When running `dev_create_instance` you will be prompted for a ThreatExchange API Token. If you have the token provide it otherwise you cna leave blank for now.

You will be prompted "Do you want to perform these actions?". Type "yes"

After Terraform creates the environment it will provide you with several outputs. One of these outputs should look like:
```
ui_url = "jeberl-org-jeberl-hma-webapp.s3-website-us-east-1.amazonaws.com"
```
Navigating to the given URL will direct you to the HMA UI.

You may need to grant user access. To do that you can follow [this tutorial](Granting-access-to-more-users)

# Further Install steps

## Connect To ThreatExchange
HMA is most powerful when connected to [ThreatExchange](Glossary#fetcher). To connect HMA to ThreatExchange, you'll need an [Application](Glossary#fetcher) on the Facebook GraphAPI that has access to ThreatExchange. You can read more about ThreatExchange [here](https://developers.facebook.com/docs/threat-exchange/getting-started) and can create an Application [here](https://developers.facebook.com/programs/threatexchange)

Once you have an Application with ThreatExchange access you can [navigate here](https://developers.facebook.com/tools/accesstoken/) to get the App's AccessToken. Then run the following commands to add the access token to your `terrraform/terraform.tfvars` file and rebuild HMA:

```
$ echo 'te_api_token = "<YOUR-ACCESS-TOKEN-HERE>"' >> terraform/terraform.tfvars
$ make dev_create_instance
```


## Customize configuration
Now that you have deployed a working version you can edit the default configuration by adding to the `terraform/terraform.tfvars` file. You can build off the example file `terraform/terraform.tfvars.example`. Here you can add your [ThreatExchange](Glossary#fetcher) AccessToken (navigate [here](https://developers.facebook.com/tools/accesstoken/) to get an access token).

