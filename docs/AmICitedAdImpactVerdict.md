# AmICitedAdImpactVerdict

Observed figures and the causal answer they cannot establish.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 
**statement** | **str** |  | 
**confidence** | **str** |  | 
**window_start** | **date** |  | 
**window_end** | **date** |  | 
**spend_micros** | **int** |  | 
**realized_orders** | **int** |  | 
**realized_revenue_micros** | **int** |  | 
**strongest_order_lag_days** | **int** |  | 
**strongest_order_correlation** | **float** |  | 
**strongest_order_sample_size** | **int** |  | 
**what_would_change_answer** | **List[str]** |  | 
**association_only** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ad_impact_verdict import AmICitedAdImpactVerdict

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAdImpactVerdict from a JSON string
am_i_cited_ad_impact_verdict_instance = AmICitedAdImpactVerdict.from_json(json)
# print the JSON string representation of the object
print(AmICitedAdImpactVerdict.to_json())

# convert the object into a dict
am_i_cited_ad_impact_verdict_dict = am_i_cited_ad_impact_verdict_instance.to_dict()
# create an instance of AmICitedAdImpactVerdict from a dict
am_i_cited_ad_impact_verdict_from_dict = AmICitedAdImpactVerdict.from_dict(am_i_cited_ad_impact_verdict_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


