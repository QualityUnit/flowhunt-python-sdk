# IssueScanScoreParts

The 0-100 parts the score is weighted from; None when not measured.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ai_visibility** | **int** |  | [optional] 
**site_health** | **int** |  | [optional] 
**crawler_access** | **int** |  | [optional] 
**speed** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.issue_scan_score_parts import IssueScanScoreParts

# TODO update the JSON string below
json = "{}"
# create an instance of IssueScanScoreParts from a JSON string
issue_scan_score_parts_instance = IssueScanScoreParts.from_json(json)
# print the JSON string representation of the object
print(IssueScanScoreParts.to_json())

# convert the object into a dict
issue_scan_score_parts_dict = issue_scan_score_parts_instance.to_dict()
# create an instance of IssueScanScoreParts from a dict
issue_scan_score_parts_from_dict = IssueScanScoreParts.from_dict(issue_scan_score_parts_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


