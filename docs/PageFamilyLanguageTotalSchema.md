# PageFamilyLanguageTotalSchema

One family's traffic summed over the members declaring one language.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**language** | **str** |  | 
**members** | **int** |  | 
**organic_clicks** | **int** |  | 
**organic_impressions** | **int** |  | 
**paid_clicks** | **int** |  | 
**visits** | **int** |  | 
**conversions** | **float** |  | 

## Example

```python
from flowhunt.models.page_family_language_total_schema import PageFamilyLanguageTotalSchema

# TODO update the JSON string below
json = "{}"
# create an instance of PageFamilyLanguageTotalSchema from a JSON string
page_family_language_total_schema_instance = PageFamilyLanguageTotalSchema.from_json(json)
# print the JSON string representation of the object
print(PageFamilyLanguageTotalSchema.to_json())

# convert the object into a dict
page_family_language_total_schema_dict = page_family_language_total_schema_instance.to_dict()
# create an instance of PageFamilyLanguageTotalSchema from a dict
page_family_language_total_schema_from_dict = PageFamilyLanguageTotalSchema.from_dict(page_family_language_total_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


