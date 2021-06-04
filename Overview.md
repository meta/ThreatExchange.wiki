# HMA at a glance

HMA was developed to help you keep your online community safe. It makes it easy for you get started on common trust-and-safety / content integrity workflows. Here's a super-quick walk-through of the HMA system.

HMA is ready-to-deploy to your AWS account. Your user's content is private. It does not leave your AWS account.

## Fetch ThreatExchange data and keep it up-to-date
[ThreatExchange](https://developers.facebook.com/docs/threat-exchange/) is a platform where participating organizations can share signals for potentially violating content using a convenient, structured, and easy-to-use API that provides privacy controls to enable sharing with only desired groups.

The HMA system automatically pulls in data for privacy-groups you are a member of and keeps it up to date.

## Route your photos and other media through HMA

Using the content submission API or by pointing HMA to an S3 bucket, you can have HMA take a look at them and see if they have been flagged by in any of the datasets pulled for privacy groups.

## Call your APIs when a match is found

You can configure HMA to make a webhook call to your systems if a match is found. You can fine tune the rules so that only those photos which match specific privacy groups or which have specific tags make the webhook call.

## Register your opinion when you do a human review

If you spend some time doing human review on content that has been flagged by HMA, you can write that opinion back to ThreatExchange. Using this feature, you can automatically take an 'action' on content that you have previously reviewed, by calling a second webhook.

----

The next steps for you would be to deploy the HMA system into your AWS account. It barely takes a minute!