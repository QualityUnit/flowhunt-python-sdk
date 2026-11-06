# AmICitedPlatformPreviewHour

One hour and its measured value.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hour** | **int** |  | 
**value** | **float** | Null when the platform did not retain or report the measure. | 
**unit** | **str** |  | 
**currency_code** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_platform_preview_hour import AmICitedPlatformPreviewHour

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPlatformPreviewHour from a JSON string
am_i_cited_platform_preview_hour_instance = AmICitedPlatformPreviewHour.from_json(json)
# print the JSON string representation of the object
print(AmICitedPlatformPreviewHour.to_json())

# convert the object into a dict
am_i_cited_platform_preview_hour_dict = am_i_cited_platform_preview_hour_instance.to_dict()
# create an instance of AmICitedPlatformPreviewHour from a dict
am_i_cited_platform_preview_hour_from_dict = AmICitedPlatformPreviewHour.from_dict(am_i_cited_platform_preview_hour_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


