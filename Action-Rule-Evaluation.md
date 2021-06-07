The [Actioner](Glossary#actioner) component of HMA controls how external systems are notified when a [Match](Glossary#matcher) is created. This is primarily used to communicate with the [Platform](Glossary#terms-and-concepts-used-in-hma) that deployed HMA.This document will describe how the Actioner makes decisions about who to notify and how it notifies them. 

The decision layer of the Actioner is the [ActionRules](Glossary#actioner) framework. You can think You can think of ActionRules as an algorithm that takes Matches as input and Actions as output. When a Match is created, it has various [Classifications](Glossary#matcher) (sometimes also called Labels) which describe the Match such as where the [Content](Glossary#hasher) came from, what [Dataset](Glossary#matcher) it matched against, where that Dataset originated, and more. The ActionRules framework reads these Classifications and determines which Actions should be run.

Actions, in turn, specify how to notify the external system. Currently, there is only one method of notifying an external system, [Webhooks](Webhooks-Reference). Read about how to set up Webhooks [here](https://github.com/facebook/ThreatExchange/wiki/Tutorial:-How-to-Notify-My-System-when-My-Content-Matches-a-Dataset).

## How to specify ActionRules

## How to Specify Actions

## What Classifications are available and how to specify them

TODO:
- Describe how Actions and ActionRules work
- Describe how Classifications are used by ActionRules (must_have_labels vs. must_not_have_labels)
- Enumerate the Classifications which are available to the ActionRules
- Describe syntax to define Classifications for must_have_labels and must_not_have_labels in the UI