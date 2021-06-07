A [Webhook](Glossary#actioner) is  configurable [HTTP request](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) sent to a [Platform](Glossary#terms-and-concepts-used-in-hma)'s system that contains a JSON object describing the [Match](Glossary#matcher) for the Platform to process. HMA allows you to configure when Webhooks are sent, what URL address they are sent to, and with what parameters. Read more about Webhooks as a concept [here](https://sendgrid.com/blog/whats-webhook/). Read more about configuring Webhook Actions in HMA [here](https://github.com/facebook/ThreatExchange/wiki/Tutorial:-How-to-Notify-My-System-when-My-Content-Matches-a-Dataset).

# Webhook Response Payload
When HMA sends a Webhook to your system is response to a Match the payload will look something like this:

```
{
  "content_key": "images/storm-2021-05-27-1f3d9958-cfb5-40c8-9cc8-5f4c96ac08e1-200100.jpg",
  "content_hash": "361da9e6cf1b72f5cea0344e5bb6e70939f4c70328ace762529cac704297354a",
  "matching_banked_signals": [
    {
      "banked_content_id": "3898865936872123",
      "bank_id": "258601789084078",
      "bank_source": "te",
      "classifications": [
        {
          "key": "Classification",
          "value": "true_positive"
        },
        {
          "key": "BankIDClassification",
          "value": "258601789084078"
        },
        {
          "key": "BankSourceClassification",
          "value": "te"
        },
        {
          "key": "BankedContentIDClassification",
          "value": "3898865936872123"
        }
      ]
    },
    {
      "banked_content_id": "3898865936872123",
      "bank_id": "303636684709969",
      "bank_source": "te",
      "classifications": [
        {
          "key": "Classification",
          "value": "true_positive"
        },
        {
          "key": "BankSourceClassification",
          "value": "te"
        },
        {
          "key": "BankIDClassification",
          "value": "303636684709969"
        },
        {
          "key": "BankedContentIDClassification",
          "value": "3898865936872123"
        }
      ]
    }
  ],
  "action_label": {
    "key": "Action",
    "value": "TryWebhookSite"
  },
  "action_rules": [
    {
      "name": "Push to Webhook",
      "action_label": {
        "key": "Action",
        "value": "TryWebhookSite"
      },
      "must_have_labels": [
        {
          "key": "BankIDClassification",
          "value": "303636684709969"
        }
      ],
      "must_not_have_labels": []
    }
  ]
}
```



## Fields in Payload
- **`content_key`** : A unique identifier for the [Content](Glossary#hasher) the Match resulted from,
- **`content_hash`** : The [Signal](Glossary#hasher) derived from the Content which generated the Match. Currently always a [Hash](Glossary#hasher)
- **`matching_banked_signals`** : A collection of [Signals](Glossary#hasher) which the Content matched (aka the [MatchedSignals](Glossary#matcher)). Note that a single piece of Content can match one or more Signals in one or more [Datasets](Glossary#matcher)
   - `banked_content_id` : The ID of the MatchedSignal which the content Matched 
   - `bank_id`: The ID of the Dataset which the MatchedSignal is present in
  "matching_banked_signals": [
    {
      "banked_content_id": "3898865936872123",
      "bank_id": "258601789084078",
      "bank_source": "te",
      "classifications": [
        {
          "key": "Classification",
          "value": "true_positive"
        },
        {
          "key": "BankIDClassification",
          "value": "258601789084078"
        },
        {
          "key": "BankSourceClassification",
          "value": "te"
        },
        {
          "key": "BankedContentIDClassification",
          "value": "3898865936872123"
        }
      ]
    },
    {
      "banked_content_id": "3898865936872123",
      "bank_id": "303636684709969",
      "bank_source": "te",
      "classifications": [
        {
          "key": "Classification",
          "value": "true_positive"
        },
        {
          "key": "BankSourceClassification",
          "value": "te"
        },
        {
          "key": "BankIDClassification",
          "value": "303636684709969"
        },
        {
          "key": "BankedContentIDClassification",
          "value": "3898865936872123"
        }
      ]
    }
  ],
  "action_label": {
    "key": "Action",
    "value": "TryWebhookSite"
  },
  "action_rules": [
    {
      "name": "Push to Webhook",
      "action_label": {
        "key": "Action",
        "value": "TryWebhookSite"
      },
      "must_have_labels": [
        {
          "key": "BankIDClassification",
          "value": "303636684709969"
        }
      ],
      "must_not_have_labels": []
    }
  ]
}
