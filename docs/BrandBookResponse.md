# BrandBookResponse

A domain's sections with how complete the book is.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** |  | 
**sections** | [**List[BrandBookSection]**](BrandBookSection.md) |  | 
**missing_kinds** | [**List[BrandBookSectionKind]**](BrandBookSectionKind.md) |  | 
**completeness** | [**BrandBookCompleteness**](BrandBookCompleteness.md) |  | 

## Example

```python
from flowhunt.models.brand_book_response import BrandBookResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BrandBookResponse from a JSON string
brand_book_response_instance = BrandBookResponse.from_json(json)
# print the JSON string representation of the object
print(BrandBookResponse.to_json())

# convert the object into a dict
brand_book_response_dict = brand_book_response_instance.to_dict()
# create an instance of BrandBookResponse from a dict
brand_book_response_from_dict = BrandBookResponse.from_dict(brand_book_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


