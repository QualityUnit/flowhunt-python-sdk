# IssueScanPages

The site audit run the scan started, mirrored from its run row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**audit_run_id** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**urls_planned** | **int** |  | [optional] 
**urls_fetched** | **int** |  | [optional] 
**urls_failed** | **int** |  | [optional] 
**recent** | [**List[IssueScanPage]**](IssueScanPage.md) |  | [optional] 

## Example

```python
from flowhunt.models.issue_scan_pages import IssueScanPages

# TODO update the JSON string below
json = "{}"
# create an instance of IssueScanPages from a JSON string
issue_scan_pages_instance = IssueScanPages.from_json(json)
# print the JSON string representation of the object
print(IssueScanPages.to_json())

# convert the object into a dict
issue_scan_pages_dict = issue_scan_pages_instance.to_dict()
# create an instance of IssueScanPages from a dict
issue_scan_pages_from_dict = IssueScanPages.from_dict(issue_scan_pages_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


