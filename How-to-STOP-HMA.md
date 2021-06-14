Stopping or Pausing HMA is easy but requires you to know exactly what you want to stop.

# Stop [Matching](Glossary#matcher) (and subsequent [Actions](Glossary#actioner)
To stop Matching on all [Content](Glossary#hasher) flowing into HMA, Navigate to the [ThreatExchange Settings Page](ThreatExchange-Settings-Page)

# Stop Sending an Action

# Stop Fetching

# Shut it all down... PERMANENTLY
We can't imagine any reason why you would ever want to shut down HMA but if your mind is set you can do so with a simple command 

But before I tell you that command I need to give all the mandatory warnings!

**This will permanently delete EVERYTHING in HMA - all data and all configurations. It will wipe AWS clean**

**Make _really really_ sure you want to do this and you don't want to just pause HMA using the steps above**

So if you're sure you can run the following command in the same location you first cloned this repo and installed HMA

```
$ terraform -chdir=terraform destroy
```

It's that easy... and that dangerous