# AmICitedAdsCorrelationDiagnostic

One spend-to-outcome Pearson coefficient and its paired sample.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**outcome** | **str** |  | 
**axis_label** | **str** |  | 
**lag_days** | **int** |  | 
**sample_size** | **int** |  | 
**coefficient** | **float** |  | 
**unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ads_correlation_diagnostic import AmICitedAdsCorrelationDiagnostic

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAdsCorrelationDiagnostic from a JSON string
am_i_cited_ads_correlation_diagnostic_instance = AmICitedAdsCorrelationDiagnostic.from_json(json)
# print the JSON string representation of the object
print(AmICitedAdsCorrelationDiagnostic.to_json())

# convert the object into a dict
am_i_cited_ads_correlation_diagnostic_dict = am_i_cited_ads_correlation_diagnostic_instance.to_dict()
# create an instance of AmICitedAdsCorrelationDiagnostic from a dict
am_i_cited_ads_correlation_diagnostic_from_dict = AmICitedAdsCorrelationDiagnostic.from_dict(am_i_cited_ads_correlation_diagnostic_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


