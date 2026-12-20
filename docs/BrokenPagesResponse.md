# BrokenPagesResponse

The stored erroring pages of a domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **str** |  | 
**fetched_at** | **str** |  | [optional] 
**total** | **int** | Erroring pages the vendor knows of | [optional] [default to 0]
**pages** | [**List[BrokenPageSchema]**](BrokenPageSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.broken_pages_response import BrokenPagesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BrokenPagesResponse from a JSON string
broken_pages_response_instance = BrokenPagesResponse.from_json(json)
# print the JSON string representation of the object
print(BrokenPagesResponse.to_json())

# convert the object into a dict
broken_pages_response_dict = broken_pages_response_instance.to_dict()
# create an instance of BrokenPagesResponse from a dict
broken_pages_response_from_dict = BrokenPagesResponse.from_dict(broken_pages_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


