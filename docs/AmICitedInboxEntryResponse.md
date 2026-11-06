# AmICitedInboxEntryResponse

One persistent, domain-scoped notification.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entry_id** | **str** |  | 
**domain_id** | **str** |  | 
**domain_name** | **str** |  | [optional] 
**kind** | [**InboxKind**](InboxKind.md) |  | 
**status** | [**InboxStatus**](InboxStatus.md) |  | 
**title** | **str** |  | 
**body** | **str** |  | 
**deep_link** | **str** |  | 
**created_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.am_i_cited_inbox_entry_response import AmICitedInboxEntryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedInboxEntryResponse from a JSON string
am_i_cited_inbox_entry_response_instance = AmICitedInboxEntryResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedInboxEntryResponse.to_json())

# convert the object into a dict
am_i_cited_inbox_entry_response_dict = am_i_cited_inbox_entry_response_instance.to_dict()
# create an instance of AmICitedInboxEntryResponse from a dict
am_i_cited_inbox_entry_response_from_dict = AmICitedInboxEntryResponse.from_dict(am_i_cited_inbox_entry_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


