# AmICitedPlatformPreviewRow

One ranked label and measured value.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **str** |  | 
**value** | **float** |  | 
**unit** | **str** |  | 
**currency_code** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_platform_preview_row import AmICitedPlatformPreviewRow

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPlatformPreviewRow from a JSON string
am_i_cited_platform_preview_row_instance = AmICitedPlatformPreviewRow.from_json(json)
# print the JSON string representation of the object
print(AmICitedPlatformPreviewRow.to_json())

# convert the object into a dict
am_i_cited_platform_preview_row_dict = am_i_cited_platform_preview_row_instance.to_dict()
# create an instance of AmICitedPlatformPreviewRow from a dict
am_i_cited_platform_preview_row_from_dict = AmICitedPlatformPreviewRow.from_dict(am_i_cited_platform_preview_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


