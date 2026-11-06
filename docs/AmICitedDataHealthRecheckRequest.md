# AmICitedDataHealthRecheckRequest

Re-run stale or missing checks within one inclusive date window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** | Workspace scope | 
**domain_id** | **str** | Domain scope | 
**start_date** | **date** | First day of the window | 
**end_date** | **date** | Last day of the window, inclusive | 

## Example

```python
from flowhunt.models.am_i_cited_data_health_recheck_request import AmICitedDataHealthRecheckRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDataHealthRecheckRequest from a JSON string
am_i_cited_data_health_recheck_request_instance = AmICitedDataHealthRecheckRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedDataHealthRecheckRequest.to_json())

# convert the object into a dict
am_i_cited_data_health_recheck_request_dict = am_i_cited_data_health_recheck_request_instance.to_dict()
# create an instance of AmICitedDataHealthRecheckRequest from a dict
am_i_cited_data_health_recheck_request_from_dict = AmICitedDataHealthRecheckRequest.from_dict(am_i_cited_data_health_recheck_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


