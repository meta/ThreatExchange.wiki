# Terms and concepts used in HMA

_**Hasher-Matcher-Actioner**_ (aka HMA) : An open-source integrity tool which a Platform can deploy to address Content Moderation problems
_**Platform**_ : An social network with a community of users who can upload Content

## HMA Components
- _**Hasher**_ : The component of HMA that takes converts Content in to Signals. Currently, the hasher can only accept a single ContentType (Photos) and can only produce a single SignalType (PDQ Hash)
- _**Matcher**_ : The component of HMA that determines which Datasets a Signal is present in and creates a Match connecting a piece of content to a Dataset. For example, HMA might have two Datasets, one for cats and one for dogs. When content is passed to the Hasher, a new Signal is produced. That Signal might be present in none, one, or both of those Datasets creating zero, one, or two Matches.
- _**Actioner**_ : The component of HMA that notifies an external system when a Match is created. This is primarily used to communicate with the Platform that deployed HMA. Note that there is a different component, Writebacker, that is used to notify Sources of Matches and other events
- _**Fetcher**_ : The component of HMA that reads from Sources to build Datasets and keep them in sync.
- _**Writebacker**_ : The component of HMA that sends information such as Opinions, Match counts, and new Signals back to the Sources.

## Core Terms for each Component
- Hasher
   - _**Content**_ : An item generate by a user of the Platform, which should be checked against the Community Standards of the Platform. Content might itself be composed of multiple pieces of content (a photo with a caption, a video that has a thumbnail, etc.)
   - ContentType
   - Hash
   - Signal
   - SignalType
- Matcher
   - Dataset
   - Match
   - ClassificationLabel
- Actioner
   - Action
   - ActionRule
- Fetcher
   - Source
- Writebacker
   - Webhook
   - Opinion
   - TruePositive
   - FalsePositive
   - Contribute

## Sources and Source Specific Concepts
- ThreatExchange
   - PrivacyGroup (aka Collaboration)
   - Application

## Other Terminology used in Content Moderation
- Community Standards
- Violation Type