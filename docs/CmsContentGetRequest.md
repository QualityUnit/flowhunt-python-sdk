# CmsContentGetRequest

Read one piece of content from the connected CMS.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content_type** | [**LinkResourceType**](LinkResourceType.md) | The type of the item: page, article, product or collection. | 
**external_id** | **str** | The id from &#x60;cms_list_content&#x60;. | 

## Example

```python
from flowhunt.models.cms_content_get_request import CmsContentGetRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CmsContentGetRequest from a JSON string
cms_content_get_request_instance = CmsContentGetRequest.from_json(json)
# print the JSON string representation of the object
print(CmsContentGetRequest.to_json())

# convert the object into a dict
cms_content_get_request_dict = cms_content_get_request_instance.to_dict()
# create an instance of CmsContentGetRequest from a dict
cms_content_get_request_from_dict = CmsContentGetRequest.from_dict(cms_content_get_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


