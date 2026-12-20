# IssueScanOrganicResult

One Google organic result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**position** | **int** |  | 
**url** | **str** |  | 
**host** | **str** |  | 
**title** | **str** |  | [optional] 
**snippet** | **str** |  | [optional] 
**is_you** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.issue_scan_organic_result import IssueScanOrganicResult

# TODO update the JSON string below
json = "{}"
# create an instance of IssueScanOrganicResult from a JSON string
issue_scan_organic_result_instance = IssueScanOrganicResult.from_json(json)
# print the JSON string representation of the object
print(IssueScanOrganicResult.to_json())

# convert the object into a dict
issue_scan_organic_result_dict = issue_scan_organic_result_instance.to_dict()
# create an instance of IssueScanOrganicResult from a dict
issue_scan_organic_result_from_dict = IssueScanOrganicResult.from_dict(issue_scan_organic_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


