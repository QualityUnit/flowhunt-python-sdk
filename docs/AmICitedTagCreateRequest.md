# AmICitedTagCreateRequest

Schema for creating an AmICited tag.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_hash** | **str** | Hash of the AmICitedDomain this tag belongs to. | 
**name** | **str** |  | 
**color** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_tag_create_request import AmICitedTagCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedTagCreateRequest from a JSON string
am_i_cited_tag_create_request_instance = AmICitedTagCreateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedTagCreateRequest.to_json())

# convert the object into a dict
am_i_cited_tag_create_request_dict = am_i_cited_tag_create_request_instance.to_dict()
# create an instance of AmICitedTagCreateRequest from a dict
am_i_cited_tag_create_request_from_dict = AmICitedTagCreateRequest.from_dict(am_i_cited_tag_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


