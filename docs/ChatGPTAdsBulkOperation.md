# ChatGPTAdsBulkOperation

One operation in a bulk job.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**operation_id** | **str** | Unique within the job; results are matched back by it. | 
**type** | **str** | One of the six documented bulk operation types. | 
**input** | **Dict[str, object]** | The bulk API&#39;s own field set for this type, which is not the single-resource one: a campaign&#39;s budget is &#x60;max_budget_micros&#x60; and an ad group&#39;s bid is a flat &#x60;max_bid_micros&#x60;. | 
**target_resource_id** | **str** | Required on an update; the resource to modify. | [optional] 
**idempotency_key** | **str** | Required on a create, unique per job. | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_bulk_operation import ChatGPTAdsBulkOperation

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsBulkOperation from a JSON string
chat_gpt_ads_bulk_operation_instance = ChatGPTAdsBulkOperation.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsBulkOperation.to_json())

# convert the object into a dict
chat_gpt_ads_bulk_operation_dict = chat_gpt_ads_bulk_operation_instance.to_dict()
# create an instance of ChatGPTAdsBulkOperation from a dict
chat_gpt_ads_bulk_operation_from_dict = ChatGPTAdsBulkOperation.from_dict(chat_gpt_ads_bulk_operation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


