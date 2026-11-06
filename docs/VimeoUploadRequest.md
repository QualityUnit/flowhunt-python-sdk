# VimeoUploadRequest

Request to upload a generated video to Vimeo.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**video_url** | **str** | URL of the generated video to upload to Vimeo (delivery or HTTP URL) | 
**name** | **str** | Title for the Vimeo video | [optional] 
**description** | **str** | Description for the Vimeo video | [optional] 
**privacy_view** | **str** | Privacy setting (anybody, nobody, password, disable, unlisted) | [optional] 
**folder_id** | **str** | Vimeo folder (project) ID to upload the video into | [optional] 

## Example

```python
from flowhunt.models.vimeo_upload_request import VimeoUploadRequest

# TODO update the JSON string below
json = "{}"
# create an instance of VimeoUploadRequest from a JSON string
vimeo_upload_request_instance = VimeoUploadRequest.from_json(json)
# print the JSON string representation of the object
print(VimeoUploadRequest.to_json())

# convert the object into a dict
vimeo_upload_request_dict = vimeo_upload_request_instance.to_dict()
# create an instance of VimeoUploadRequest from a dict
vimeo_upload_request_from_dict = VimeoUploadRequest.from_dict(vimeo_upload_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


