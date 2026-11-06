# AmICitedProviderSourcesResponse

How many positioned citations one engine gave one host.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **str** |  | 
**sources** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_provider_sources_response import AmICitedProviderSourcesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedProviderSourcesResponse from a JSON string
am_i_cited_provider_sources_response_instance = AmICitedProviderSourcesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedProviderSourcesResponse.to_json())

# convert the object into a dict
am_i_cited_provider_sources_response_dict = am_i_cited_provider_sources_response_instance.to_dict()
# create an instance of AmICitedProviderSourcesResponse from a dict
am_i_cited_provider_sources_response_from_dict = AmICitedProviderSourcesResponse.from_dict(am_i_cited_provider_sources_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


