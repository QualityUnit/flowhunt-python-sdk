# IssueScanSpeed

Field data for the origin and lab results for a few pages.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**crux** | [**IssueScanCrux**](IssueScanCrux.md) |  | [optional] 
**lab** | [**List[IssueScanLabPage]**](IssueScanLabPage.md) |  | [optional] 
**lighthouse_report_id** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.issue_scan_speed import IssueScanSpeed

# TODO update the JSON string below
json = "{}"
# create an instance of IssueScanSpeed from a JSON string
issue_scan_speed_instance = IssueScanSpeed.from_json(json)
# print the JSON string representation of the object
print(IssueScanSpeed.to_json())

# convert the object into a dict
issue_scan_speed_dict = issue_scan_speed_instance.to_dict()
# create an instance of IssueScanSpeed from a dict
issue_scan_speed_from_dict = IssueScanSpeed.from_dict(issue_scan_speed_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


