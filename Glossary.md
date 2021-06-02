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
### Hasher
   - _**Content**_ : An item generate by a user of the Platform, which should be checked against the Community Standards of the Platform. Content might itself be composed of multiple pieces of content (a photo with a caption, a video that has a thumbnail, etc.)
   - _**ContentType**_ : A category of Content which has a specific set of SignalTypes that can be generated from it (by the Hasher) and  compared against (by the Matcher). For example, Photo is a ContentType which can generate various SignalTypes such as PDQ, PDQ+OCR, or Photo MD5. Currently, "Photo" is the only ContentType supported by HMA though there are plans to support Video, Text, and URLs in the future
   - _**Signal**_ : An input to a MatchingAlgorithm that can be used to identify Content
   - _**SignalType**_ : A category of Signals that are derived from Content in the same way and can be compared against other Signals of the same SignalType via a MatchingAlgorithm
   - _**HashingAlgorithm**_ : An algorithm that can take a Photo or Video Content and create a Signal from it. Read more [here](https://en.wikipedia.org/wiki/Perceptual_hashing)
   - _**Hash**_ : The output of a HashingAlgorithm and a subset of Signals 

### Matcher
   - _**Dataset**_ : A collection of Signals who's content is purportedly are all related. For example, HMA may contain a cat Dataset of PDQ Hashes of cat Photos.
   - _**MatchingAlgorithm**_ : An algorithm that can take a Signal and a Dataset and determine if the Signal is present in the Dataset.
   - _**Match**_ : The output of a MatchingAlgorithm. If a Match is created because a Signal was present in a Dataset, it _usually_ implies that the Content from which the Signal was derived fits the purpose of the Dataset. In our example above, it would imply the Content is _probably_ a picture of a cat. 

### Actioner
   - _**Action**_ : A method for notifying a system outside of HMA that a Match, usually the Platform, has occurred. For example, after a piece of Content matched the cat Dataset, the Platform should be notified so that it can review the piece of content and, if it is truly a cat, remove it for violating the Platform's Community Standards. HMA currently supports only 
a


al - Webhook
   - ActionRule

### Fetcher
   - Source

### Writebacker
   - Opinion
   - TruePositive
   - FalsePositive
   - Contribute

## Sources and Source Specific Concepts
### ThreatExchange
   - PrivacyGroup (aka Collaboration)
   - Application

## Other Terminology used in Content Moderation
- Community Standards
- Violation Type