# AmICitedProviderCitationRateResponse

How often one assistant cited us for this query's prompts.  ``rate`` and its interval are null below the run floor. The counts are still given: \"cited in 0 of 3 runs\" is honest, \"0%\" is not.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **str** |  | 
**runs** | **int** |  | 
**cited_runs** | **int** |  | 
**rate** | **float** |  | [optional] 
**rate_low** | **float** |  | [optional] 
**rate_high** | **float** |  | [optional] 
**sufficient_runs** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_provider_citation_rate_response import AmICitedProviderCitationRateResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedProviderCitationRateResponse from a JSON string
am_i_cited_provider_citation_rate_response_instance = AmICitedProviderCitationRateResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedProviderCitationRateResponse.to_json())

# convert the object into a dict
am_i_cited_provider_citation_rate_response_dict = am_i_cited_provider_citation_rate_response_instance.to_dict()
# create an instance of AmICitedProviderCitationRateResponse from a dict
am_i_cited_provider_citation_rate_response_from_dict = AmICitedProviderCitationRateResponse.from_dict(am_i_cited_provider_citation_rate_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


