# CmsContentCreateRequest

A new page or post for the connected CMS.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**post_type** | **str** | A post type slug from &#x60;cms_list_post_types&#x60;, e.g. post or page. | 
**title** | **str** | The title. | 
**body_markdown** | **str** | The body in markdown; images in it are uploaded to the CMS. | 
**slug** | **str** | The URL slug. | [optional] 
**excerpt** | **str** | A summary. | [optional] 
**cover_image_url** | **str** | A public image URL for the cover. | [optional] 
**cover_image_alt** | **str** | Alt text of the cover image. | [optional] 
**tags** | **List[str]** | Existing tag names. | [optional] 
**categories** | **List[str]** | Existing category names. | [optional] 
**status** | **str** | draft (default) or publish. Publish only when the user asked. | [optional] [default to 'draft']

## Example

```python
from flowhunt.models.cms_content_create_request import CmsContentCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CmsContentCreateRequest from a JSON string
cms_content_create_request_instance = CmsContentCreateRequest.from_json(json)
# print the JSON string representation of the object
print(CmsContentCreateRequest.to_json())

# convert the object into a dict
cms_content_create_request_dict = cms_content_create_request_instance.to_dict()
# create an instance of CmsContentCreateRequest from a dict
cms_content_create_request_from_dict = CmsContentCreateRequest.from_dict(cms_content_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


