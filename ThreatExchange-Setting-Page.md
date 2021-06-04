The ThreatExchange tab on the Settings page is used to configure Datasets read from ThreatExchange PrivacyGroups. 
# Dataset Details
* Dataset Name : Read from the PrivacyGroup in ThreatExchange, currently non-editable. If the PrivacyGroup is currently in use, the background color is blue. If not, it's gray.
* Information : shows the description of each dataset.
* ID : Read from the PrivacyGroup in ThreatExchange, currently non-editable.
* HashCount : how many Signals are in the Dataset contains in S3 bucket.
* MatchCount : How many Matches have occurred against this Dataset.
* Fetcher Active : this toggle is used to control Fetching from the ThreatExchange PrivacyGroup to keep Datasets in Sync. If switched on, the Fetcher will keep the given Dataset in sync with the ThreatExchange PrivacyGroup. If switched off, the Dataset will remain unchanged until it is switched on again. For more information, please refer to [this page](Fetching-data-from-ThreatExchange).
* Matcher active : this toggle is used to control matching against the Dataset. If on, Signals will be matched against the dataset. If off, the Dataset will be ignored by the Matcher.
* Writeback : if the dataset is in use, toggle can be switched on and off. If not, the toggle will be disabled. For more Information, please refer to [this page](How-to-disable-writebacks-to-ThreatExchange).
* save button : if fetcher active or write back is changed, save button shows.
* delete button : if the privacy group is not currently in use, delete button shows.
![](https://github.com/facebook/ThreatExchange/blob/901a487ae42bbe59dad18be4d091481a771dbc2c/hasher-matcher-actioner/docs/images/Dataset.png)
# Sync Button
 when click "Sync" button, it will sync datasets between ThreatExchange and DynamoDB.
* If a privacy group is in ThreatExchange but not in DynamoDB, add that privacy group to DynamoDB as a dataset.
* If a dataset is in DynamoDB but the same privacy group is not in ThreatExchange, mark it as currently not in use in DynamoDB.
# Save Button
* when click "Save" button, save changes to DynamoDB, currently only support saving fetcher active, matcher active and write back.
# Delete Button
* when click "Delete" button, delete this privacy group from DynamoDB because it's not currently in use.
# Test Photos
* Instructions on how to download images from copydays and use them to match.
* Click create button to create the testing config from copydays.
![](https://github.com/facebook/ThreatExchange/blob/901a487ae42bbe59dad18be4d091481a771dbc2c/hasher-matcher-actioner/docs/images/testphotos.png)