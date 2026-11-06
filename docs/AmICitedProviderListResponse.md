# AmICitedProviderListResponse

Response payload for the AmICited scraper-provider registry.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AmICitedProviderResponse]**](AmICitedProviderResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_provider_list_response import AmICitedProviderListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedProviderListResponse from a JSON string
am_i_cited_provider_list_response_instance = AmICitedProviderListResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedProviderListResponse.to_json())

# convert the object into a dict
am_i_cited_provider_list_response_dict = am_i_cited_provider_list_response_instance.to_dict()
# create an instance of AmICitedProviderListResponse from a dict
am_i_cited_provider_list_response_from_dict = AmICitedProviderListResponse.from_dict(am_i_cited_provider_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


