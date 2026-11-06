# CmsContentResponse

One page, post, product or collection with its raw markup.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content_type** | [**LinkResourceType**](LinkResourceType.md) |  | 
**external_id** | **str** |  | 
**path** | **str** |  | 
**title** | **str** |  | 
**html** | **str** |  | 
**chars** | **int** | Length of the full markup before truncation. | 
**truncated** | **bool** | True when &#x60;html&#x60; was cut to fit. | 

## Example

```python
from flowhunt.models.cms_content_response import CmsContentResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CmsContentResponse from a JSON string
cms_content_response_instance = CmsContentResponse.from_json(json)
# print the JSON string representation of the object
print(CmsContentResponse.to_json())

# convert the object into a dict
cms_content_response_dict = cms_content_response_instance.to_dict()
# create an instance of CmsContentResponse from a dict
cms_content_response_from_dict = CmsContentResponse.from_dict(cms_content_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


