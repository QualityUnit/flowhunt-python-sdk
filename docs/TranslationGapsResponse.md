# TranslationGapsResponse

One page of families, ranked by the head's organic clicks, most first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**gaps** | [**List[TranslationGapSchema]**](TranslationGapSchema.md) |  | 
**total** | **int** |  | 
**limit** | **int** |  | 
**offset** | **int** |  | 
**date_range** | [**PageFamilyDateRangeSchema**](PageFamilyDateRangeSchema.md) |  | 
**comparison_date_range** | [**PageFamilyDateRangeSchema**](PageFamilyDateRangeSchema.md) |  | [optional] 
**comparison_gaps** | [**List[TranslationGapSchema]**](TranslationGapSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.translation_gaps_response import TranslationGapsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of TranslationGapsResponse from a JSON string
translation_gaps_response_instance = TranslationGapsResponse.from_json(json)
# print the JSON string representation of the object
print(TranslationGapsResponse.to_json())

# convert the object into a dict
translation_gaps_response_dict = translation_gaps_response_instance.to_dict()
# create an instance of TranslationGapsResponse from a dict
translation_gaps_response_from_dict = TranslationGapsResponse.from_dict(translation_gaps_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


