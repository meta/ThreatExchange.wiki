## Introduction
![An diagram of HMA](https://user-images.githubusercontent.com/1654004/130529518-caaca375-9d06-4003-a2b9-7dbd35b663a6.png)

Hasher-Matcher-Actioner HMA is an open-source, turn-key trust-and-safety system. You can setup HMA to scan through content on your platform and flag potential violations. You can configure rules in HMA to automatically take actions (such as enqueue to a review system) when these potential violations are flagged.

HMA can pull in data from Facebook's [ThreatExchange](https://developers.facebook.com/docs/threat-exchange/) API (if you are a member) and use that to flag content.

### Why would I want HMA?
To scan you platform for content that might violate your terms of service based on a known list of violating content, or you already are participating in [ThreatExchange](https://developers.facebook.com/docs/threat-exchange/) and don't want to invest in writing integrations from scratch.

#### What kinds of capabilities does HMA have?
As of now, only Photo PDQ image similarity is supported. PDQ is a "copy detection" algorithm. It can help find copies or images that a human would say are the same. It can't find new content like machine learning can. Over time, HMA may gain more functionality.

* ✅ Ready
* 🚧 In development or planned 2021
* 📋 Planned / Long Term

| Content Type | Signal Types |  |
| --- | --- | --- |
| Photos  | ✅ PDQ  | 📋 PDQ+OCR
| Videos | 🚧 MD5 | 📋 TMK+PDQF
| Text | 📋 Hamming | 📋 TBD Similarity Hash
| URL | TBD

### Where is the data hosted?
You run your own instance of HMA and have control of the contents you evaluate. You end up having to pay the hosting costs as a result. If someone else runs an instance and says you can call it, then they host the data.

#### How does HMA use external APIs?
If you configure it to, HMA will connect to external APIs (like ThreatExchange) to get signals and hashes to compare against. 

HMA does not share any data that you do not explicitly share by configuring it to do so. No metrics, no telemetry, etc. You can configure it to give feedback on signals that others have hosted (SEEN, true/false positive reporting), but it won't do so if you don't.

#### Can I use HMA without connecting to external APIs?
Right now HMA can only match against collections of signals stored in [ThreatExchange](https://developers.facebook.com/docs/threat-exchange/), but you can use ThreatExchange's privacy controls to only share those signals with yourself. That's not a great solution, and we are aiming to provide local-only support.

### How long does it take to start using HMA?
You can get a test deployment up in roughly an hour, especially if you are already familiar with tools such as Terraform. 

The time to fully integrate into your infrastructure might require:
1. Setting up any custom AWS environment things you need (VPCs, routing, access controls, SSO)
2. Adding a hook in your content flow to trigger an API call for HMA to evaluate content.
3. Adding an endpoint in your admin tooling to receive callbacks from HMA to react to content it has flagged.
4. Setting configuration in HMA to download the right datasets and route matches.
5. Running some kind of experiment to slowly turn up traffic into HMA, make a judgement on the performance of the results.

A well-motivated engineer with access to all the resources they would need might take 1-2 weeks to do the above.

### What scale can HMA run at?
We have a target of processing 4k images/sec. In practice, we can currently hit 1.3k images/sec. However, the bottleneck is the hashing component. If you move the hashing to occur inside your own infrastructure, the "MA" version of HMA can hit 4k+ images/sec.

### How expensive is it to run HMA?
HMA is built off AWS lambda. If it's getting no traffic, it's almost-but-not-quite-free to run (queue polling events currently lead to ~$1 of charges a month in our testing, but please monitor and use limits in your setup).

As of last benchmarking in March 2021, the cost for 1MB images was 1 cent per 1000 images. Computing hashes in your own infrastructure can reduce the cost, as hashing is the most expensive component. 

### I already have some integrity tools, and don't need all the bells and whistles.
You can just skip to only using subsets of it. Check out [[What are the Different Ways that I Can Use HMA?]]

If AWS itself is a dealbreaker, you can try adapting the code to work with other clouds, or just use the underlying libraries, which live [in this same repo](https://github.com/facebook/ThreatExchange/tree/master/python-threatexchange).

# Wiki Content
### First Steps
[Overview](Overview) | [Installation](Installation) | [Glossary of Terms](Glossary) | [Demo Video](https://youtu.be/xjkwlYGf7Cg)

### Concepts
* [What does HMA do with your media?](What-does-HMA-do-with-your-media%3F)
* [How does your media flow through the HMA?](How-does-your-media-flow-through-HMA%3F)
* [[What are the Different Ways that I Can Use HMA? | What-are-the-Different-Ways-that-I-Can-Use-HMA?]]

### Pages
[Matches](The-Matches-Page) | [Submit Content](Submit-Content) | [Content Details](Content-Details)

### Settings Pages
[ThreatExchange](ThreatExchange-Settings-Page) | [Action](The-Action-Page) | [Action Rules](The-Action-Rules-Page)

### Tutorials
* [Fetching data from ThreatExchange](Fetching-data-from-ThreatExchange)
* [Manually submitting photos to HMA](https://github.com/facebook/ThreatExchange/wiki/Tutorial:-Manually-Submitting-Photos-to-HMA)
* [Programmatically submitting photos to HMA](https://github.com/facebook/ThreatExchange/wiki/Tutorial:-Programmatically-Submitting-Photos-to-HMA)
* [Uploading Datasets to HMA](Uploading-Your-Own-Datasets)
* [How to Connect My s3 Bucket to HMA](How-to-Connect-your-s3-Bucket-to-HMA%3F)
* [How to Notify My System when My Content Matches a Dataset?](https://github.com/facebook/ThreatExchange/wiki/Tutorial:-How-to-Notify-My-System-when-My-Content-Matches-a-Dataset)
* [Granting access to more users](Granting-access-to-more-users)
* [Disabling writebacks: How to not report matches to ThreatExchange](How-to-disable-writebacks-to-ThreatExchange)
* [Reporting matches as False Positive or True Positive to ThreatExchange](Reporting-Opinions)
* [STOP or PAUSE the system](How-to-STOP-HMA)

### Advanced Tutorials - COMING SOON
* [Viewing logs of various components of the system]
* [Installing HMA within a VPC]

### Reference
* [Content Submissions API](Content-Submissions-API)
* [DynamoDB Schema Design](DynamoDB-Design)
* [Action Rule Evaluation](Action-Rule-Evaluation)
* [Webhooks](Webhooks-Reference)
* [PDQ Hashing](https://github.com/facebook/ThreatExchange/tree/master/pdq#readme)

