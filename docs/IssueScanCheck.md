# IssueScanCheck

One agent-readability check of the homepage.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**passed** | **bool** |  | 
**severity** | **str** |  | 
**message** | **str** |  | 

## Example

```python
from flowhunt.models.issue_scan_check import IssueScanCheck

# TODO update the JSON string below
json = "{}"
# create an instance of IssueScanCheck from a JSON string
issue_scan_check_instance = IssueScanCheck.from_json(json)
# print the JSON string representation of the object
print(IssueScanCheck.to_json())

# convert the object into a dict
issue_scan_check_dict = issue_scan_check_instance.to_dict()
# create an instance of IssueScanCheck from a dict
issue_scan_check_from_dict = IssueScanCheck.from_dict(issue_scan_check_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


