# AmICitedObservedAdsResponse

Every sponsored placement seen across a domain's prompts, newest first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | 
**totals** | [**AmICitedObservedAdsTotals**](AmICitedObservedAdsTotals.md) |  | 
**ads** | [**List[AmICitedObservedAd]**](AmICitedObservedAd.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_observed_ads_response import AmICitedObservedAdsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedObservedAdsResponse from a JSON string
am_i_cited_observed_ads_response_instance = AmICitedObservedAdsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedObservedAdsResponse.to_json())

# convert the object into a dict
am_i_cited_observed_ads_response_dict = am_i_cited_observed_ads_response_instance.to_dict()
# create an instance of AmICitedObservedAdsResponse from a dict
am_i_cited_observed_ads_response_from_dict = AmICitedObservedAdsResponse.from_dict(am_i_cited_observed_ads_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


