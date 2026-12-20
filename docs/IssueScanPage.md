# IssueScanPage

One page the scan checked.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**status_code** | **int** |  | [optional] 
**issue_codes** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.issue_scan_page import IssueScanPage

# TODO update the JSON string below
json = "{}"
# create an instance of IssueScanPage from a JSON string
issue_scan_page_instance = IssueScanPage.from_json(json)
# print the JSON string representation of the object
print(IssueScanPage.to_json())

# convert the object into a dict
issue_scan_page_dict = issue_scan_page_instance.to_dict()
# create an instance of IssueScanPage from a dict
issue_scan_page_from_dict = IssueScanPage.from_dict(issue_scan_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


