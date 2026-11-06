# AmICitedProviderResponse

One entry in the AmICited scraper-provider registry.  The provider registry is the canonical list of scraper-provider slugs the backend supports. The frontend uses this to render the per-prompt \"providers\" multi-select — a single source of truth so a new provider ships without a frontend change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**slug** | **str** |  | 
**enabled** | **bool** |  | 
**premium** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_provider_response import AmICitedProviderResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedProviderResponse from a JSON string
am_i_cited_provider_response_instance = AmICitedProviderResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedProviderResponse.to_json())

# convert the object into a dict
am_i_cited_provider_response_dict = am_i_cited_provider_response_instance.to_dict()
# create an instance of AmICitedProviderResponse from a dict
am_i_cited_provider_response_from_dict = AmICitedProviderResponse.from_dict(am_i_cited_provider_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


