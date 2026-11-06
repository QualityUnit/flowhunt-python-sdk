# AmICitedEshopGeoProfitabilityResponse

Market profitability for one domain and window, checked against the shop.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**countries** | [**List[AmICitedEshopGeoProfitLine]**](AmICitedEshopGeoProfitLine.md) |  | 
**cities** | [**List[AmICitedEshopGeoProfitLine]**](AmICitedEshopGeoProfitLine.md) |  | 
**assertions** | [**List[AmICitedEshopConsistencyCheck]**](AmICitedEshopConsistencyCheck.md) | Whether the geo mart still agrees with the daily mart it rolls up. | 
**margin_alerts** | [**List[AmICitedEshopMarginAlert]**](AmICitedEshopMarginAlert.md) | Sustained runs outside the prior smoothed margin corridor. | 
**smoothing_window_days** | **int** |  | 
**alert_run_days** | **int** |  | 
**margin_corridor_half_width** | **float** |  | 
**margin_alert_status** | **str** |  | 
**margin_alert_unavailable_reason** | **str** |  | 
**margin_observation_count** | **int** |  | 
**margin_is_estimate** | **bool** | Whether margin and contribution rest on assumed costs: the shop has no cost inputs, or some revenue in the window has no product cost. | 
**currency_code** | **str** |  | 
**min_orders_for_confidence** | **int** | Shown in the UI, so the guardrail is stated rather than implied. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_geo_profitability_response import AmICitedEshopGeoProfitabilityResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopGeoProfitabilityResponse from a JSON string
am_i_cited_eshop_geo_profitability_response_instance = AmICitedEshopGeoProfitabilityResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopGeoProfitabilityResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_geo_profitability_response_dict = am_i_cited_eshop_geo_profitability_response_instance.to_dict()
# create an instance of AmICitedEshopGeoProfitabilityResponse from a dict
am_i_cited_eshop_geo_profitability_response_from_dict = AmICitedEshopGeoProfitabilityResponse.from_dict(am_i_cited_eshop_geo_profitability_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


