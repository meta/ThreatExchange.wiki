HMA is all about matching content but how can you learn when a match has occurred? Rather than constantly checking the Matches Page [ADD LINK], we can notify your system directly. HMA uses [Webhooks](https://sendgrid.com/blog/whats-webhook/) as its notification framework.

Webhooks are [HTTP requests](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) sent to your system whenever a match occurs that contain a JSON object describing the match for your system to process. How does that work?

## Step 1 - Set up an endpoint to consume the Webhooks
Let's say we've set up HMA to match content in a ThreatExchange "Cats" collaboration. Every time we upload a photo to HMA it is compared to the other hashes in the collaboration to determine whether or not it is a cat. If a match is found, we want to notify our system so that one of our reviewers can confirm that it is, in fact, a cat.

First, we need to set up a client-side endpoint on our system to receive the webhooks from HMA so that when a match occurs we can be notified. If you aren't sure how to do this, [here's a tutorial on consuming webhooks using python](https://blog.bearer.sh/consume-webhooks-with-python/).

For our example, we'll want to set an endpoint on our system that sends the image for review after being notified of a match.

If you'd like to skip this step for now, you can create a test webhook at webhook.site and use the link provided there in the next step

## Step 2 - Create an Action to send a webhook
Now that we have our client endpoint set up, we want to configure HMA to notify the client of a match. To do this we navigate to HMA and click on Settings in the bottom left and then navigate to the "Actions" tab. Press the "+" to create a new Action and give it a unique name. Ensure that the Actioner Type is set to "WebhookActioner". In the URL field add the endpoint URL from Step 1 that will consume the webhook and select the HTTP type your endpoint is expecting (usually `POST`). You can additionally specify any headers to be included in the webhook payload taht can be used for authentication or additional client-side logic. Press the save checkmark when done.

[IMAGE OF ACTIONS PAGE]

## Step 3 - Create ActionRule to trigger your Action when a match occurs
Having created an Action to notify our endpoint, we now need to specify when that Action should be called. ActionRules are how we define the logic for when to call an Action after a match. Navigate to the "Action Rules" tab of the setting page to create an ActionRule.

## Step 2 - Confirm Your Matches
Now that we have a webhook set up we want to confirm that matches are occuring in HMA. If matches are set up correctly, when we upload a cat image, we should see a match on the Matches Page [ADD LINK] that looks like this below

[Image of matches page]

> NOTE: Read this tutorial [LINK] if you are not currently fetching data from ThreatExchange

> NOTE: Read this tutorial [LINK] if you are not currently matching data

Navigate to the content details page by clicking `View Details for this matched content`. You should see something that looks like this



For example, after a match occurs you may want to send it to be reviewed manually on your platform. In that case you


Here's how to set up a simple python app to consume webhooks