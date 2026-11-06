# CmsPostTypeResponse

One content type the CMS stores, with its taxonomies.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**slug** | **str** |  | 
**name** | **str** |  | 
**resource_type** | [**LinkResourceType**](LinkResourceType.md) |  | [optional] 
**description** | **str** |  | [optional] [default to '']
**taxonomies** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.cms_post_type_response import CmsPostTypeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CmsPostTypeResponse from a JSON string
cms_post_type_response_instance = CmsPostTypeResponse.from_json(json)
# print the JSON string representation of the object
print(CmsPostTypeResponse.to_json())

# convert the object into a dict
cms_post_type_response_dict = cms_post_type_response_instance.to_dict()
# create an instance of CmsPostTypeResponse from a dict
cms_post_type_response_from_dict = CmsPostTypeResponse.from_dict(cms_post_type_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


