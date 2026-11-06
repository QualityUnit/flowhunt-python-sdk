# AmICitedImageGenerateRequest

Prompt and options for one Photomatic AI image generation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt** | **str** | What the image should show, e.g. a blog cover | 
**aspect_ratio** | **str** | Aspect ratio of the images | [optional] [default to '16:9']
**count** | **int** | How many images to generate | [optional] [default to 1]
**model** | **str** | Image model; defaults to flux-schnell | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_image_generate_request import AmICitedImageGenerateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedImageGenerateRequest from a JSON string
am_i_cited_image_generate_request_instance = AmICitedImageGenerateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedImageGenerateRequest.to_json())

# convert the object into a dict
am_i_cited_image_generate_request_dict = am_i_cited_image_generate_request_instance.to_dict()
# create an instance of AmICitedImageGenerateRequest from a dict
am_i_cited_image_generate_request_from_dict = AmICitedImageGenerateRequest.from_dict(am_i_cited_image_generate_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


