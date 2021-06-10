So, you have setup the HMA instance within your AWS account and are submitting content and getting flagged photos. But you want to stop reporting the `saw_this_too` opinion to ThreatExchange. Here's how you go about doing that.


* **From the HMA UI, click on the settings link on the bottom left of the page**
<img src="https://github.com/facebook/ThreatExchange/blob/14505d09bc4587948b8790a04226d384d2da4326/hasher-matcher-actioner/docs/images/HMA-Settings-Page-Location.png" width="480px"/>

* To turn on and off ```saw_this_too``` and opinion change write backs toggle _**Writeback(Seen?)**_
    * This will need to be done individually for all desired datasets
<img src="/facebook/ThreatExchange/blob/master/hasher-matcher-actioner/docs/images/HMA-TESettings-Privacy-Group-WritebackSeen-highlight.png?raw=true" alt="HMA-TESettings-Privacy-Group-WritebackSeen-highlight.png" width="555" height="492">

### That's it, you're all set!


