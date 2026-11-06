# CmsContentPageResponse

One page of content ids and where the next page starts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ids** | **List[str]** |  | 
**next_cursor** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.cms_content_page_response import CmsContentPageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CmsContentPageResponse from a JSON string
cms_content_page_response_instance = CmsContentPageResponse.from_json(json)
# print the JSON string representation of the object
print(CmsContentPageResponse.to_json())

# convert the object into a dict
cms_content_page_response_dict = cms_content_page_response_instance.to_dict()
# create an instance of CmsContentPageResponse from a dict
cms_content_page_response_from_dict = CmsContentPageResponse.from_dict(cms_content_page_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


