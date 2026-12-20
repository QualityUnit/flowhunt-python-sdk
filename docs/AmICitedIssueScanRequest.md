# AmICitedIssueScanRequest

The domain to scan and the browser's timezone.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** |  | 
**timezone** | **str** |  | [optional] [default to 'UTC']
**visibility_only** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_issue_scan_request import AmICitedIssueScanRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIssueScanRequest from a JSON string
am_i_cited_issue_scan_request_instance = AmICitedIssueScanRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedIssueScanRequest.to_json())

# convert the object into a dict
am_i_cited_issue_scan_request_dict = am_i_cited_issue_scan_request_instance.to_dict()
# create an instance of AmICitedIssueScanRequest from a dict
am_i_cited_issue_scan_request_from_dict = AmICitedIssueScanRequest.from_dict(am_i_cited_issue_scan_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


