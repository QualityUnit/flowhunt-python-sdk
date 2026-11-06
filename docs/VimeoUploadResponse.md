# VimeoUploadResponse

Result of uploading a generated video to Vimeo.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**video_uri** | **str** | The Vimeo URI of the created video (e.g. /videos/123456789) | [optional] 
**size** | **int** | Number of bytes uploaded to Vimeo | 
**complete** | **bool** | Whether all bytes were transferred to Vimeo | 

## Example

```python
from flowhunt.models.vimeo_upload_response import VimeoUploadResponse

# TODO update the JSON string below
json = "{}"
# create an instance of VimeoUploadResponse from a JSON string
vimeo_upload_response_instance = VimeoUploadResponse.from_json(json)
# print the JSON string representation of the object
print(VimeoUploadResponse.to_json())

# convert the object into a dict
vimeo_upload_response_dict = vimeo_upload_response_instance.to_dict()
# create an instance of VimeoUploadResponse from a dict
vimeo_upload_response_from_dict = VimeoUploadResponse.from_dict(vimeo_upload_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


