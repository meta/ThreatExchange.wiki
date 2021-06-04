Action Rules tab is used to configure action rules, the action rule determines what Actions, if any, should be performed as a result when a match is found. For more information, please refer to [this page](Glossary) 
# Create an action rule
* Click "+" button to create a new action rule, fill out all required fields, select an action to be triggered for the action rule. Click "√" to save or click "X" to cancel. 
    * Name has to be unique
    * You can add datasets in "Labeled As" column so that an action can be triggered when matches found based on those datasets. You can also add datasets in "Not Labeled As" column to stop triggering actions for specific datasets.Checkout the [ActionRule Reference documentation](Action-Rule-Evaluation) for more descriptions of these fields and additionally customization options.  
    * Please note once you select the action for an action rule, in order to make any changes or delete the action, you will have to remove the relationship between the action and the action rule first. 
    * For more information, please refer to [this page](https://github.com/facebook/ThreatExchange/wiki/Tutorial:-How-to-Notify-My-System-when-My-Content-Matches-a-Dataset) 
![](https://github.com/facebook/ThreatExchange/blob/901a487ae42bbe59dad18be4d091481a771dbc2c/hasher-matcher-actioner/docs/images/Create%20ActionRule.png)
# Edit an action rule
* Click "pencil" button to edit an action rule, make changes, click "√" to save or click "X" to cancel.
![](https://github.com/facebook/ThreatExchange/blob/24d1effd4f81bed6c97aa9feed3d32c427e40d0e/hasher-matcher-actioner/docs/images/edit%20action%20rules.png)
# Delete an action rule
* Click "trash bin" button to delete an action rule. 
![](https://github.com/facebook/ThreatExchange/blob/24d1effd4f81bed6c97aa9feed3d32c427e40d0e/hasher-matcher-actioner/docs/images/delete%20action%20rules.png)