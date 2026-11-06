# AmICitedHourlyAdsOrders

Hourly ads beside orders, retaining null when no ad observation exists.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**hour_of_day** | **int** |  | 
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**reach** | **int** | Null because supported sources do not report unique hourly reach. | 
**clicks** | **int** |  | 
**platform_conversions** | **float** |  | 
**orders** | **int** |  | 
**revenue_micros** | **int** |  | 
**cpo_micros** | **float** |  | 
**roas** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_hourly_ads_orders import AmICitedHourlyAdsOrders

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedHourlyAdsOrders from a JSON string
am_i_cited_hourly_ads_orders_instance = AmICitedHourlyAdsOrders.from_json(json)
# print the JSON string representation of the object
print(AmICitedHourlyAdsOrders.to_json())

# convert the object into a dict
am_i_cited_hourly_ads_orders_dict = am_i_cited_hourly_ads_orders_instance.to_dict()
# create an instance of AmICitedHourlyAdsOrders from a dict
am_i_cited_hourly_ads_orders_from_dict = AmICitedHourlyAdsOrders.from_dict(am_i_cited_hourly_ads_orders_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


