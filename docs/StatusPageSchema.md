# StatusPageSchema

Authenticated status-page row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status_page_id** | **str** |  | 
**domain_id** | **str** |  | [optional] 
**title** | **str** |  | 
**slug** | **str** |  | 
**monitor_ids** | **List[str]** |  | [optional] [default to []]
**is_published** | **bool** |  | 
**show_history_days** | **int** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.status_page_schema import StatusPageSchema

# TODO update the JSON string below
json = "{}"
# create an instance of StatusPageSchema from a JSON string
status_page_schema_instance = StatusPageSchema.from_json(json)
# print the JSON string representation of the object
print(StatusPageSchema.to_json())

# convert the object into a dict
status_page_schema_dict = status_page_schema_instance.to_dict()
# create an instance of StatusPageSchema from a dict
status_page_schema_from_dict = StatusPageSchema.from_dict(status_page_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


