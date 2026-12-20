# BrandBookVersionsResponse

A section's saved versions, newest first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**section_id** | **str** |  | 
**versions** | [**List[BrandBookSectionVersionSummary]**](BrandBookSectionVersionSummary.md) |  | 

## Example

```python
from flowhunt.models.brand_book_versions_response import BrandBookVersionsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BrandBookVersionsResponse from a JSON string
brand_book_versions_response_instance = BrandBookVersionsResponse.from_json(json)
# print the JSON string representation of the object
print(BrandBookVersionsResponse.to_json())

# convert the object into a dict
brand_book_versions_response_dict = brand_book_versions_response_instance.to_dict()
# create an instance of BrandBookVersionsResponse from a dict
brand_book_versions_response_from_dict = BrandBookVersionsResponse.from_dict(brand_book_versions_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


