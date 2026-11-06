# AmICitedTopDomainsResponse

Response payload for the AmICited top-cited-domains view.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | [optional] 
**entries** | [**List[AmICitedTopDomainEntry]**](AmICitedTopDomainEntry.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_top_domains_response import AmICitedTopDomainsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedTopDomainsResponse from a JSON string
am_i_cited_top_domains_response_instance = AmICitedTopDomainsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedTopDomainsResponse.to_json())

# convert the object into a dict
am_i_cited_top_domains_response_dict = am_i_cited_top_domains_response_instance.to_dict()
# create an instance of AmICitedTopDomainsResponse from a dict
am_i_cited_top_domains_response_from_dict = AmICitedTopDomainsResponse.from_dict(am_i_cited_top_domains_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


