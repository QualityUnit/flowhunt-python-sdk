# StatusPageUpdateRequest

Payload for updating a status page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | [optional] 
**monitor_ids** | **List[str]** |  | [optional] 
**domain_id** | **str** |  | [optional] 
**is_published** | **bool** |  | [optional] 
**show_history_days** | **int** | Deprecated; public status pages always show 24h and 90d charts. | [optional] 

## Example

```python
from flowhunt.models.status_page_update_request import StatusPageUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of StatusPageUpdateRequest from a JSON string
status_page_update_request_instance = StatusPageUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(StatusPageUpdateRequest.to_json())

# convert the object into a dict
status_page_update_request_dict = status_page_update_request_instance.to_dict()
# create an instance of StatusPageUpdateRequest from a dict
status_page_update_request_from_dict = StatusPageUpdateRequest.from_dict(status_page_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


