# BrandBookSectionVersionSummary

One saved version of a section, without its body.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version_id** | **str** |  | 
**title** | **str** |  | 
**description** | **str** |  | 
**created_at** | **str** |  | 

## Example

```python
from flowhunt.models.brand_book_section_version_summary import BrandBookSectionVersionSummary

# TODO update the JSON string below
json = "{}"
# create an instance of BrandBookSectionVersionSummary from a JSON string
brand_book_section_version_summary_instance = BrandBookSectionVersionSummary.from_json(json)
# print the JSON string representation of the object
print(BrandBookSectionVersionSummary.to_json())

# convert the object into a dict
brand_book_section_version_summary_dict = brand_book_section_version_summary_instance.to_dict()
# create an instance of BrandBookSectionVersionSummary from a dict
brand_book_section_version_summary_from_dict = BrandBookSectionVersionSummary.from_dict(brand_book_section_version_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


