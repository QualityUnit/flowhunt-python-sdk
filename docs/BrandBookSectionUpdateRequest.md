# BrandBookSectionUpdateRequest

Apply explicitly supplied mutable fields to a Brand Book section.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | [optional] 
**kind** | [**BrandBookSectionKind**](BrandBookSectionKind.md) |  | [optional] 
**description** | **str** |  | [optional] 
**body** | **str** |  | [optional] 
**load_mode** | [**BrandBookLoadMode**](BrandBookLoadMode.md) |  | [optional] 
**position** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.brand_book_section_update_request import BrandBookSectionUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BrandBookSectionUpdateRequest from a JSON string
brand_book_section_update_request_instance = BrandBookSectionUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(BrandBookSectionUpdateRequest.to_json())

# convert the object into a dict
brand_book_section_update_request_dict = brand_book_section_update_request_instance.to_dict()
# create an instance of BrandBookSectionUpdateRequest from a dict
brand_book_section_update_request_from_dict = BrandBookSectionUpdateRequest.from_dict(brand_book_section_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


