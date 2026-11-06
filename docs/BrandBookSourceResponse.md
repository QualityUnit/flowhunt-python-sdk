# BrandBookSourceResponse

The saved source section; ``truncated`` when the text was cut to fit.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**section** | [**BrandBookSection**](BrandBookSection.md) |  | 
**truncated** | **bool** |  | 

## Example

```python
from flowhunt.models.brand_book_source_response import BrandBookSourceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BrandBookSourceResponse from a JSON string
brand_book_source_response_instance = BrandBookSourceResponse.from_json(json)
# print the JSON string representation of the object
print(BrandBookSourceResponse.to_json())

# convert the object into a dict
brand_book_source_response_dict = brand_book_source_response_instance.to_dict()
# create an instance of BrandBookSourceResponse from a dict
brand_book_source_response_from_dict = BrandBookSourceResponse.from_dict(brand_book_source_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


