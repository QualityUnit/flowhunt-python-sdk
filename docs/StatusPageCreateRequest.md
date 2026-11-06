# StatusPageCreateRequest

Payload for creating a status page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**monitor_ids** | **List[str]** |  | 
**domain_id** | **str** |  | [optional] 
**is_published** | **bool** |  | [optional] [default to False]
**show_history_days** | **int** | Deprecated; public status pages always show 24h and 90d charts. | [optional] [default to 90]

## Example

```python
from flowhunt.models.status_page_create_request import StatusPageCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of StatusPageCreateRequest from a JSON string
status_page_create_request_instance = StatusPageCreateRequest.from_json(json)
# print the JSON string representation of the object
print(StatusPageCreateRequest.to_json())

# convert the object into a dict
status_page_create_request_dict = status_page_create_request_instance.to_dict()
# create an instance of StatusPageCreateRequest from a dict
status_page_create_request_from_dict = StatusPageCreateRequest.from_dict(status_page_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


