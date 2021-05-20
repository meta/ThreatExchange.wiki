# Quick install guide

Before you can use HMA, you need to deploy the system to your cloud. The installation will provision AWS resources necessary for running HMA and will provide you with a URL to the user interface.

## Installing dependencies

HMA uses [terraform](https://www.terraform.io/) to describe infrastructure. You will need the [terraform command-line tool](https://www.terraform.io/downloads.html) installed to get started.

TODO: Create an ECR repository if it is not possible to use public docker images for lambdas.

## Configuration

Before you terraform your HMA deployment, there are a few configuration files you need to adjust.