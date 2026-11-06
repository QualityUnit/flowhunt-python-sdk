# AmICitedInboxListResponse

A page of persistent notifications for one domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AmICitedInboxEntryResponse]**](AmICitedInboxEntryResponse.md) |  | 
**total** | **int** |  | 
**page** | **int** |  | 
**page_size** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_inbox_list_response import AmICitedInboxListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedInboxListResponse from a JSON string
am_i_cited_inbox_list_response_instance = AmICitedInboxListResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedInboxListResponse.to_json())

# convert the object into a dict
am_i_cited_inbox_list_response_dict = am_i_cited_inbox_list_response_instance.to_dict()
# create an instance of AmICitedInboxListResponse from a dict
am_i_cited_inbox_list_response_from_dict = AmICitedInboxListResponse.from_dict(am_i_cited_inbox_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


