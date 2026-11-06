# AmICitedPlatformPreviewHeadline

A headline value and the nullable daily series behind it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **float** |  | 
**label** | **str** |  | 
**series** | **List[float]** | Requested days in order. Null means unavailable, not zero. | 
**unit** | **str** |  | 
**currency_code** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_platform_preview_headline import AmICitedPlatformPreviewHeadline

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPlatformPreviewHeadline from a JSON string
am_i_cited_platform_preview_headline_instance = AmICitedPlatformPreviewHeadline.from_json(json)
# print the JSON string representation of the object
print(AmICitedPlatformPreviewHeadline.to_json())

# convert the object into a dict
am_i_cited_platform_preview_headline_dict = am_i_cited_platform_preview_headline_instance.to_dict()
# create an instance of AmICitedPlatformPreviewHeadline from a dict
am_i_cited_platform_preview_headline_from_dict = AmICitedPlatformPreviewHeadline.from_dict(am_i_cited_platform_preview_headline_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


