# AmICitedInboxUnreadCountResponse

Unread persistent notification count for one domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 
**by_kind** | **Dict[str, int]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_inbox_unread_count_response import AmICitedInboxUnreadCountResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedInboxUnreadCountResponse from a JSON string
am_i_cited_inbox_unread_count_response_instance = AmICitedInboxUnreadCountResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedInboxUnreadCountResponse.to_json())

# convert the object into a dict
am_i_cited_inbox_unread_count_response_dict = am_i_cited_inbox_unread_count_response_instance.to_dict()
# create an instance of AmICitedInboxUnreadCountResponse from a dict
am_i_cited_inbox_unread_count_response_from_dict = AmICitedInboxUnreadCountResponse.from_dict(am_i_cited_inbox_unread_count_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


