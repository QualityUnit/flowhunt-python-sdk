# AmICitedComparisonAmICitedHourlyAdsOrders


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**AmICitedHourlyAdsOrders**](AmICitedHourlyAdsOrders.md) |  | 
**previous** | [**AmICitedHourlyAdsOrders**](AmICitedHourlyAdsOrders.md) |  | 
**changes** | **Dict[str, float]** |  | 
**status** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_comparison_am_i_cited_hourly_ads_orders import AmICitedComparisonAmICitedHourlyAdsOrders

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedComparisonAmICitedHourlyAdsOrders from a JSON string
am_i_cited_comparison_am_i_cited_hourly_ads_orders_instance = AmICitedComparisonAmICitedHourlyAdsOrders.from_json(json)
# print the JSON string representation of the object
print(AmICitedComparisonAmICitedHourlyAdsOrders.to_json())

# convert the object into a dict
am_i_cited_comparison_am_i_cited_hourly_ads_orders_dict = am_i_cited_comparison_am_i_cited_hourly_ads_orders_instance.to_dict()
# create an instance of AmICitedComparisonAmICitedHourlyAdsOrders from a dict
am_i_cited_comparison_am_i_cited_hourly_ads_orders_from_dict = AmICitedComparisonAmICitedHourlyAdsOrders.from_dict(am_i_cited_comparison_am_i_cited_hourly_ads_orders_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


