# AmICitedTagUpdateRequest

Schema for updating an AmICited tag.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**color** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_tag_update_request import AmICitedTagUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedTagUpdateRequest from a JSON string
am_i_cited_tag_update_request_instance = AmICitedTagUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedTagUpdateRequest.to_json())

# convert the object into a dict
am_i_cited_tag_update_request_dict = am_i_cited_tag_update_request_instance.to_dict()
# create an instance of AmICitedTagUpdateRequest from a dict
am_i_cited_tag_update_request_from_dict = AmICitedTagUpdateRequest.from_dict(am_i_cited_tag_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


