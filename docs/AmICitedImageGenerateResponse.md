# AmICitedImageGenerateResponse

Images produced by one generation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**images** | [**List[AmICitedGeneratedImage]**](AmICitedGeneratedImage.md) |  | 
**aspect_ratio** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_image_generate_response import AmICitedImageGenerateResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedImageGenerateResponse from a JSON string
am_i_cited_image_generate_response_instance = AmICitedImageGenerateResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedImageGenerateResponse.to_json())

# convert the object into a dict
am_i_cited_image_generate_response_dict = am_i_cited_image_generate_response_instance.to_dict()
# create an instance of AmICitedImageGenerateResponse from a dict
am_i_cited_image_generate_response_from_dict = AmICitedImageGenerateResponse.from_dict(am_i_cited_image_generate_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


