# IssueScanScore

The scan's overall 0-100 score and its verdict.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **int** |  | 
**verdict** | **str** |  | 
**parts** | [**IssueScanScoreParts**](IssueScanScoreParts.md) |  | 

## Example

```python
from flowhunt.models.issue_scan_score import IssueScanScore

# TODO update the JSON string below
json = "{}"
# create an instance of IssueScanScore from a JSON string
issue_scan_score_instance = IssueScanScore.from_json(json)
# print the JSON string representation of the object
print(IssueScanScore.to_json())

# convert the object into a dict
issue_scan_score_dict = issue_scan_score_instance.to_dict()
# create an instance of IssueScanScore from a dict
issue_scan_score_from_dict = IssueScanScore.from_dict(issue_scan_score_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


