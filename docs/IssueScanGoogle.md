# IssueScanGoogle

Google's organic results for the showcase prompts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**results** | [**List[IssueScanGoogleResult]**](IssueScanGoogleResult.md) |  | [optional] 

## Example

```python
from flowhunt.models.issue_scan_google import IssueScanGoogle

# TODO update the JSON string below
json = "{}"
# create an instance of IssueScanGoogle from a JSON string
issue_scan_google_instance = IssueScanGoogle.from_json(json)
# print the JSON string representation of the object
print(IssueScanGoogle.to_json())

# convert the object into a dict
issue_scan_google_dict = issue_scan_google_instance.to_dict()
# create an instance of IssueScanGoogle from a dict
issue_scan_google_from_dict = IssueScanGoogle.from_dict(issue_scan_google_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


