# CmsWriteResponse

What the CMS now holds after a create or publish.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**external_id** | **str** |  | 
**status** | **str** |  | 
**url** | **str** |  | [optional] 
**edit_url** | **str** |  | [optional] 
**images_offloaded** | **int** |  | [optional] [default to 0]
**warnings** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.cms_write_response import CmsWriteResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CmsWriteResponse from a JSON string
cms_write_response_instance = CmsWriteResponse.from_json(json)
# print the JSON string representation of the object
print(CmsWriteResponse.to_json())

# convert the object into a dict
cms_write_response_dict = cms_write_response_instance.to_dict()
# create an instance of CmsWriteResponse from a dict
cms_write_response_from_dict = CmsWriteResponse.from_dict(cms_write_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


