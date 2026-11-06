# AmICitedUnifiedPagesPlatformResponse

A connected platform and whether it reported data in the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**present** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_unified_pages_platform_response import AmICitedUnifiedPagesPlatformResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUnifiedPagesPlatformResponse from a JSON string
am_i_cited_unified_pages_platform_response_instance = AmICitedUnifiedPagesPlatformResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedUnifiedPagesPlatformResponse.to_json())

# convert the object into a dict
am_i_cited_unified_pages_platform_response_dict = am_i_cited_unified_pages_platform_response_instance.to_dict()
# create an instance of AmICitedUnifiedPagesPlatformResponse from a dict
am_i_cited_unified_pages_platform_response_from_dict = AmICitedUnifiedPagesPlatformResponse.from_dict(am_i_cited_unified_pages_platform_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


