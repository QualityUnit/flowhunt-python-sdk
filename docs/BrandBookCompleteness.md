# BrandBookCompleteness

How many of the fixed section kinds have at least one section.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**covered** | **int** |  | 
**total** | **int** |  | 
**missing_kinds** | [**List[BrandBookSectionKind]**](BrandBookSectionKind.md) |  | 

## Example

```python
from flowhunt.models.brand_book_completeness import BrandBookCompleteness

# TODO update the JSON string below
json = "{}"
# create an instance of BrandBookCompleteness from a JSON string
brand_book_completeness_instance = BrandBookCompleteness.from_json(json)
# print the JSON string representation of the object
print(BrandBookCompleteness.to_json())

# convert the object into a dict
brand_book_completeness_dict = brand_book_completeness_instance.to_dict()
# create an instance of BrandBookCompleteness from a dict
brand_book_completeness_from_dict = BrandBookCompleteness.from_dict(brand_book_completeness_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


