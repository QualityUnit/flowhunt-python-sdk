# IssueScanBot

Whether one crawler may fetch the site root.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**allowed** | **bool** |  | 

## Example

```python
from flowhunt.models.issue_scan_bot import IssueScanBot

# TODO update the JSON string below
json = "{}"
# create an instance of IssueScanBot from a JSON string
issue_scan_bot_instance = IssueScanBot.from_json(json)
# print the JSON string representation of the object
print(IssueScanBot.to_json())

# convert the object into a dict
issue_scan_bot_dict = issue_scan_bot_instance.to_dict()
# create an instance of IssueScanBot from a dict
issue_scan_bot_from_dict = IssueScanBot.from_dict(issue_scan_bot_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


