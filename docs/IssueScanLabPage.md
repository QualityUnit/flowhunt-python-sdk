# IssueScanLabPage

One page's Lighthouse lab result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**status** | **str** |  | [optional] [default to 'pending']
**performance** | **int** |  | [optional] 
**accessibility** | **int** |  | [optional] 
**best_practices** | **int** |  | [optional] 
**seo** | **int** |  | [optional] 
**lcp_ms** | **int** |  | [optional] 
**cls** | **float** |  | [optional] 
**tbt_ms** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.issue_scan_lab_page import IssueScanLabPage

# TODO update the JSON string below
json = "{}"
# create an instance of IssueScanLabPage from a JSON string
issue_scan_lab_page_instance = IssueScanLabPage.from_json(json)
# print the JSON string representation of the object
print(IssueScanLabPage.to_json())

# convert the object into a dict
issue_scan_lab_page_dict = issue_scan_lab_page_instance.to_dict()
# create an instance of IssueScanLabPage from a dict
issue_scan_lab_page_from_dict = IssueScanLabPage.from_dict(issue_scan_lab_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


