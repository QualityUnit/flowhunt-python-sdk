# AmICitedUnifiedKeywordPlatformResponse

A platform this domain has connected, and whether it reported anything.  `present` is what separates the empty state from the partial one: a workspace with one connected platform and one still importing must be told which of the two the table is missing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**present** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_unified_keyword_platform_response import AmICitedUnifiedKeywordPlatformResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUnifiedKeywordPlatformResponse from a JSON string
am_i_cited_unified_keyword_platform_response_instance = AmICitedUnifiedKeywordPlatformResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedUnifiedKeywordPlatformResponse.to_json())

# convert the object into a dict
am_i_cited_unified_keyword_platform_response_dict = am_i_cited_unified_keyword_platform_response_instance.to_dict()
# create an instance of AmICitedUnifiedKeywordPlatformResponse from a dict
am_i_cited_unified_keyword_platform_response_from_dict = AmICitedUnifiedKeywordPlatformResponse.from_dict(am_i_cited_unified_keyword_platform_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


