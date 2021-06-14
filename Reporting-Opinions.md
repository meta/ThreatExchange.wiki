[Opinions](Glossary#writebacker) are subjective decisions made by a [Platform](Glossary#terms-and-concepts-used-in-hma) about [Match](Glossary#matcher). Currently, users can report two Opinions about a Match: [TruePositive](Glossary#writebacker) and [FalsePositive](Glossary#writebacker). A TruePositive Opinion indicates that the Platform believes that the [Signal](Glossary#hasher) rightfully belongs to the Dataset it has matched to. A FalsePositive Opinion indicates that the Platform believes that the Signal should not be in the Dataset it has matched to.

# Why Provide Opinions about Content?

# How to Provide Opinions about Content

It's easy to report Opinions through the HMA UI. From the [Content Details Page](Content-Details) page, you can view all Matches for a piece of Content. Click the Opinion button for a Match row and mark the Content as TruePositive or FalsePositive. When you do so, the Source of the Matched Dataset will be notified of your Opinion.

A few things to note:
- Opinions correspond to Matches not to [Content](Glossary#hasher). Since a single piece of Content can Match multiple [Datasets](Glossary#matcher) and can Match multiple Signals within a single Dataset, one piece of content can be marked both TruePositive and FalsePositive.
- After you provide an Opinion for a piece of Content, it can take several minutes to save as the Source of the Dataset is notified. While your Opinion is being sent to the Source and being read again, you cannot update the Opinion. This can take several minutes depending on how often you are Fetching data. While your Opinion is being propagated, the box will appear grey.

