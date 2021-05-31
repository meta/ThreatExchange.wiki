## What does HMA do with your media?

Let's first show you the boundaries that HMA works within. Within your AWS account, you have many resources like S3 buckets, EC2 instances, lambda functions of your own. You spin up an instance of HMA inside this account. 

Image here

### Submitting content to HMA for flagging

Once it is up and running, you get an API you can submit your content to. HMA keeps itself up-to-date with ThreatExchange for the privacy groups or collaborations you have access to. Once a piece of content is submitted, HMA (still within your cloud provider account) compares that content to these ThreatExchange datasets and flags content that may be violating.

### Receiving flagged or potentially-violating content

There are two ways for your systems to receive flagged content from HMA.

a. You can configure a webhook
b. You can call an API