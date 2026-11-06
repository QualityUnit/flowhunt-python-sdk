# AmICitedPlatformPreviewCard

The aggregate belonging to one report card.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**report_key** | **str** |  | 
**headline** | [**AmICitedPlatformPreviewHeadline**](AmICitedPlatformPreviewHeadline.md) |  | [optional] 
**rows** | [**List[AmICitedPlatformPreviewRow]**](AmICitedPlatformPreviewRow.md) |  | [optional] 
**hours** | [**List[AmICitedPlatformPreviewHour]**](AmICitedPlatformPreviewHour.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_platform_preview_card import AmICitedPlatformPreviewCard

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPlatformPreviewCard from a JSON string
am_i_cited_platform_preview_card_instance = AmICitedPlatformPreviewCard.from_json(json)
# print the JSON string representation of the object
print(AmICitedPlatformPreviewCard.to_json())

# convert the object into a dict
am_i_cited_platform_preview_card_dict = am_i_cited_platform_preview_card_instance.to_dict()
# create an instance of AmICitedPlatformPreviewCard from a dict
am_i_cited_platform_preview_card_from_dict = AmICitedPlatformPreviewCard.from_dict(am_i_cited_platform_preview_card_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


