# AmICitedTagResponse

Response schema for an AmICited tag.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tag_id** | **str** |  | 
**workspace_id** | **str** |  | 
**domain_hash** | **str** |  | 
**name** | **str** |  | 
**color** | **str** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.am_i_cited_tag_response import AmICitedTagResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedTagResponse from a JSON string
am_i_cited_tag_response_instance = AmICitedTagResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedTagResponse.to_json())

# convert the object into a dict
am_i_cited_tag_response_dict = am_i_cited_tag_response_instance.to_dict()
# create an instance of AmICitedTagResponse from a dict
am_i_cited_tag_response_from_dict = AmICitedTagResponse.from_dict(am_i_cited_tag_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


