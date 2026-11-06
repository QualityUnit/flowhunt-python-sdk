# BrandBookSectionCreateRequest

Create one Brand Book section for an AmICited domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | [**BrandBookSectionKind**](BrandBookSectionKind.md) |  | 
**title** | **str** |  | 
**description** | **str** |  | [optional] [default to '']
**body** | **str** |  | [optional] [default to '']
**load_mode** | [**BrandBookLoadMode**](BrandBookLoadMode.md) |  | [optional] 
**domain_id** | **str** |  | 

## Example

```python
from flowhunt.models.brand_book_section_create_request import BrandBookSectionCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BrandBookSectionCreateRequest from a JSON string
brand_book_section_create_request_instance = BrandBookSectionCreateRequest.from_json(json)
# print the JSON string representation of the object
print(BrandBookSectionCreateRequest.to_json())

# convert the object into a dict
brand_book_section_create_request_dict = brand_book_section_create_request_instance.to_dict()
# create an instance of BrandBookSectionCreateRequest from a dict
brand_book_section_create_request_from_dict = BrandBookSectionCreateRequest.from_dict(brand_book_section_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


