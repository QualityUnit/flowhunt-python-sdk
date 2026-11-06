# CmsContentListRequest

List one page of a content type from the connected CMS.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content_type** | [**LinkResourceType**](LinkResourceType.md) | What to list: page, article (post), product or collection. | 
**cursor** | **str** | The &#x60;next_cursor&#x60; of the previous page, if any. | [optional] 
**limit** | **int** | Ids per page, 1 to 50. | [optional] [default to 20]

## Example

```python
from flowhunt.models.cms_content_list_request import CmsContentListRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CmsContentListRequest from a JSON string
cms_content_list_request_instance = CmsContentListRequest.from_json(json)
# print the JSON string representation of the object
print(CmsContentListRequest.to_json())

# convert the object into a dict
cms_content_list_request_dict = cms_content_list_request_instance.to_dict()
# create an instance of CmsContentListRequest from a dict
cms_content_list_request_from_dict = CmsContentListRequest.from_dict(cms_content_list_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


