# BrandBookSectionVersion

One saved version of a section, with its body.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version_id** | **str** |  | 
**title** | **str** |  | 
**description** | **str** |  | 
**created_at** | **str** |  | 
**body** | **str** |  | 

## Example

```python
from flowhunt.models.brand_book_section_version import BrandBookSectionVersion

# TODO update the JSON string below
json = "{}"
# create an instance of BrandBookSectionVersion from a JSON string
brand_book_section_version_instance = BrandBookSectionVersion.from_json(json)
# print the JSON string representation of the object
print(BrandBookSectionVersion.to_json())

# convert the object into a dict
brand_book_section_version_dict = brand_book_section_version_instance.to_dict()
# create an instance of BrandBookSectionVersion from a dict
brand_book_section_version_from_dict = BrandBookSectionVersion.from_dict(brand_book_section_version_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


