# IssueScanGoogleResult

The top organic results for one showcase prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**your_position** | **int** |  | [optional] 
**top** | [**List[IssueScanOrganicResult]**](IssueScanOrganicResult.md) |  | [optional] 

## Example

```python
from flowhunt.models.issue_scan_google_result import IssueScanGoogleResult

# TODO update the JSON string below
json = "{}"
# create an instance of IssueScanGoogleResult from a JSON string
issue_scan_google_result_instance = IssueScanGoogleResult.from_json(json)
# print the JSON string representation of the object
print(IssueScanGoogleResult.to_json())

# convert the object into a dict
issue_scan_google_result_dict = issue_scan_google_result_instance.to_dict()
# create an instance of IssueScanGoogleResult from a dict
issue_scan_google_result_from_dict = IssueScanGoogleResult.from_dict(issue_scan_google_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


