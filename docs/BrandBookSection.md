# BrandBookSection

Public fields of one Brand Book section.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**section_id** | **str** |  | 
**domain_id** | **str** |  | 
**kind** | [**BrandBookSectionKind**](BrandBookSectionKind.md) |  | 
**title** | **str** |  | 
**slug** | **str** |  | 
**description** | **str** |  | 
**body** | **str** |  | 
**load_mode** | [**BrandBookLoadMode**](BrandBookLoadMode.md) |  | 
**position** | **int** |  | 
**source** | [**BrandBookSectionSource**](BrandBookSectionSource.md) |  | 
**created_by_user_id** | **str** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.brand_book_section import BrandBookSection

# TODO update the JSON string below
json = "{}"
# create an instance of BrandBookSection from a JSON string
brand_book_section_instance = BrandBookSection.from_json(json)
# print the JSON string representation of the object
print(BrandBookSection.to_json())

# convert the object into a dict
brand_book_section_dict = brand_book_section_instance.to_dict()
# create an instance of BrandBookSection from a dict
brand_book_section_from_dict = BrandBookSection.from_dict(brand_book_section_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


