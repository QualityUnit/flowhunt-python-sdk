# AmICitedAdsCorrelations

Association-only lag diagnostics with an explicit observation floor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**minimum_observations** | **int** |  | 
**association_only** | **bool** |  | 
**diagnostics** | [**List[AmICitedAdsCorrelationDiagnostic]**](AmICitedAdsCorrelationDiagnostic.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_ads_correlations import AmICitedAdsCorrelations

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAdsCorrelations from a JSON string
am_i_cited_ads_correlations_instance = AmICitedAdsCorrelations.from_json(json)
# print the JSON string representation of the object
print(AmICitedAdsCorrelations.to_json())

# convert the object into a dict
am_i_cited_ads_correlations_dict = am_i_cited_ads_correlations_instance.to_dict()
# create an instance of AmICitedAdsCorrelations from a dict
am_i_cited_ads_correlations_from_dict = AmICitedAdsCorrelations.from_dict(am_i_cited_ads_correlations_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


