# IssueScanPrompt

One showcase prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**text** | **str** |  | 

## Example

```python
from flowhunt.models.issue_scan_prompt import IssueScanPrompt

# TODO update the JSON string below
json = "{}"
# create an instance of IssueScanPrompt from a JSON string
issue_scan_prompt_instance = IssueScanPrompt.from_json(json)
# print the JSON string representation of the object
print(IssueScanPrompt.to_json())

# convert the object into a dict
issue_scan_prompt_dict = issue_scan_prompt_instance.to_dict()
# create an instance of IssueScanPrompt from a dict
issue_scan_prompt_from_dict = IssueScanPrompt.from_dict(issue_scan_prompt_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


