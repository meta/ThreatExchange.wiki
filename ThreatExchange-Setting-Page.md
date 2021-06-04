The ThreatExchange tab of the Settings page is used to configure Datasets, currently all Datasets comes from ThreatExchange PrivacyGroups. 
# Dataset Details
* Dataset Name : comes from the privacy group in ThreatExchange, currently non-editable. If the privacy group is currently in use, the background color is blue. If not, it's gray .
* Information : shows the description of each dataset.
* Id : comes from the privacy group in ThreatExchange, currently non-editable.
* HashCount : shows how many hashing data each privacy group contains in S3 bucket.
* MatchCount : shows how many matching records found based on this dataset.
* Fetcher active : this toggle switch is used to control fetching hashing data from the ThreatExchange's privacy group. If the dataset is in use, toggle can be switched on and off. If not, the toggle will be disabled. For more information, please refer to [this page](Fetching-data-from-ThreatExchange).
* Matcher active : this toggle switch is used to control matching process using the dataset. If the dataset is in use, toggle can be switched on and off. If not, the toggle will be disabled. 
* write back : if the dataset is in use, toggle can be switched on and off. If not, the toggle will be disabled. For more Information, please refer to [this page](How-to-disable-writebacks-to-ThreatExchange).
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