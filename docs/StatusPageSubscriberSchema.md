# StatusPageSubscriberSchema

Authenticated subscriber row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**subscriber_id** | **str** |  | 
**status_page_id** | **str** |  | 
**email** | **str** |  | 
**confirmed_at** | **datetime** |  | [optional] 
**created_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.status_page_subscriber_schema import StatusPageSubscriberSchema

# TODO update the JSON string below
json = "{}"
# create an instance of StatusPageSubscriberSchema from a JSON string
status_page_subscriber_schema_instance = StatusPageSubscriberSchema.from_json(json)
# print the JSON string representation of the object
print(StatusPageSubscriberSchema.to_json())

# convert the object into a dict
status_page_subscriber_schema_dict = status_page_subscriber_schema_instance.to_dict()
# create an instance of StatusPageSubscriberSchema from a dict
status_page_subscriber_schema_from_dict = StatusPageSubscriberSchema.from_dict(status_page_subscriber_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


