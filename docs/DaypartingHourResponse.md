# DaypartingHourResponse

Compare one hour's Meta spend share with realized shop order share.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hour_of_day** | **int** |  | 
**meta_observed** | **bool** |  | 
**meta_spend_micros** | **int** |  | 
**meta_impressions** | **int** |  | 
**meta_clicks** | **int** |  | 
**realized_orders** | **int** |  | 
**realized_net_revenue_micros** | **int** |  | 
**meta_spend_share** | **float** |  | 
**realized_order_share** | **float** |  | 
**share_gap** | **float** |  | 
**absolute_share_gap** | **float** |  | 
**cost_per_realized_order_micros** | **float** |  | 
**cost_per_realized_order_unavailable_reason** | **str** |  | 
**roas** | **float** |  | 
**roas_unavailable_reason** | **str** |  | 
**orders_per_thousand_impressions** | **float** |  | 
**orders_per_thousand_impressions_unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.dayparting_hour_response import DaypartingHourResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DaypartingHourResponse from a JSON string
dayparting_hour_response_instance = DaypartingHourResponse.from_json(json)
# print the JSON string representation of the object
print(DaypartingHourResponse.to_json())

# convert the object into a dict
dayparting_hour_response_dict = dayparting_hour_response_instance.to_dict()
# create an instance of DaypartingHourResponse from a dict
dayparting_hour_response_from_dict = DaypartingHourResponse.from_dict(dayparting_hour_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


