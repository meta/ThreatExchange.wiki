HMA is all about matching content but how can you learn when a match has occurred? Rather than constantly checking the Matches Page [ADD LINK], we can notify your system directly. HMA uses [Webhooks](https://sendgrid.com/blog/whats-webhook/) as its notification framework.

Webhooks are [HTTP requests](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) sent to your system whenever a match occurs that contain a JSON object describing the match for your system to process. How does that work?

## Step 1 - Set up an API to consume the Webhooks
Let's say we've set up HMA to match content in a ThreatExchange "Cats" collaboration. Every time we upload a photo to HMA it is compared to the other hashes in the collaboration to determine whether or not it is a cat. If a match is found, we want to notify our system so that one of our reviewers can confirm that it is, in fact, a cat.

First, we need to set up our system to receive the webhooks from HMA so that when a match occurs we can be notified. If you aren't sure how to do this, [here's a tutorial on consuming webhooks using python](https://blog.bearer.sh/consume-webhooks-with-python/).

For our example, we'll want to set up our system to send the image for review after a match occurs.

If you'd like to skip this step for now you can create a test webhook at webhook.site



## Step 1 - Confirm Your Matches


> NOTE: Read this tutorial [LINK] if you are not currently fetching data from ThreatExchange
> NOTE: Read this tutorial [LINK] if you are not currently matching data

If matches are set up correctly, when we upload a cat image, we should see a match on the Matches Page [ADD LINK] that looks like this below


## Step 3 - Create Action to notify your API
## Step 4 - Create ActionRule to trigger the Action when a match occurs


For example, after a match occurs you may want to send it to be reviewed manually on your platform. In that case you


Here's how to set up a simple python app to consume webhooks