HMA is using [Fetcher](https://github.com/facebook/ThreatExchange/wiki/Glossary) to read [Signals](https://github.com/facebook/ThreatExchange/wiki/Glossary) and [Opinions](https://github.com/facebook/ThreatExchange/wiki/Glossary) from [ThreatExchange](https://developers.facebook.com/docs/threat-exchange/getting-started) to build [Datasets](https://github.com/facebook/ThreatExchange/wiki/Glossary) and keep them in sync. The [Fetcher](https://github.com/facebook/ThreatExchange/wiki/Glossary)(an AWS lambda function) is automatically running every 15 minutes by default, fetching data from ThreatExchange based on what [PrivacyGroups](https://github.com/facebook/ThreatExchange/wiki/Glossary) you have access to, then build/update HMA datasets in S3 bucket. You can find the python code [here](https://github.com/facebook/ThreatExchange/blob/master/hasher-matcher-actioner/hmalib/lambdas/fetcher.py)
# Change the frequency of the Fetcher
We are using a Terraform variable to configure the frequency of fetching data from the [ThreatExchange](https://developers.facebook.com/docs/threat-exchange/getting-started). To change it, go to ```/ThreatExchange/hasher-matcher-actioner/terraform/terraform.tfvars``` and change the value of ```fetch_frequency```, rebuild and deploy the image. For example, if you want to change it to 10 minutes, you will do following steps: 
* update ```fetch_frequency = "10 minutes"``` in **terraform.tfvars**  

![](https://github.com/facebook/ThreatExchange/blob/8ad29d12d96b52da6de8c607ac5a54f7633fea6d/hasher-matcher-actioner/docs/images/fetcher%20frequency.png)
* go to terraform folder, run command ```terraform apply```
# Start/Stop Fetching data from ThreatExchange
You can start/stop fetching data from ThreatExchange for specific datasets.   
* Select _**Settings**_ in left bottom, go to ThreatExchange tab

![](https://github.com/facebook/ThreatExchange/blob/31d8c61a3f5c8f746db772157bf13f311bf1969c/hasher-matcher-actioner/docs/images/ThreatExchange%20tab.png)
* Toggle off the _**Fetcher Active**_ for specific datasets

![](https://github.com/facebook/ThreatExchange/blob/31d8c61a3f5c8f746db772157bf13f311bf1969c/hasher-matcher-actioner/docs/images/Fetcher%20Active.png)