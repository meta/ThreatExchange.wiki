Stopping or Pausing all of HMA is easy but requires you to know exactly what you want to stop.

# Stop Everything

# Stop Fetching

# Stop Sending action

# Shut it all down... PERMENANTLY 
We can't imagine any reason why you would ever want to shut down HMA but if your mind is set you can do so with a simple command 

But before I tell you that command I need to give all the mandatory warnings!

**This will permanently delete ALL the data in HMA - all data related to Content and all Configurations. It will wipe AWS clean**

**Make _really really_ sure you want to do this and you dont want to just pause HMA using the steps above**

So if you're sure you can run the following command in the same location you first cloned this repo and installed HMA

```
$ terraform -chdir=terraform destroy
```

It's that easy... and that dangerous