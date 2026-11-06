# TranslationGapSchema

A family missing a language most other families in the workspace carry.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**family_id** | **str** |  | 
**head_url** | **str** |  | 
**head_organic_clicks** | **int** |  | [optional] 
**languages_present** | **List[str]** |  | 
**missing_languages** | **List[str]** |  | 

## Example

```python
from flowhunt.models.translation_gap_schema import TranslationGapSchema

# TODO update the JSON string below
json = "{}"
# create an instance of TranslationGapSchema from a JSON string
translation_gap_schema_instance = TranslationGapSchema.from_json(json)
# print the JSON string representation of the object
print(TranslationGapSchema.to_json())

# convert the object into a dict
translation_gap_schema_dict = translation_gap_schema_instance.to_dict()
# create an instance of TranslationGapSchema from a dict
translation_gap_schema_from_dict = TranslationGapSchema.from_dict(translation_gap_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


