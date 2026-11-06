# DaypartingDayOfMonthResponse

Carry per-occurrence delivery for one present calendar day number.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day_of_month** | **int** |  | 
**occurrence_count** | **int** |  | 
**meta_observed** | **bool** |  | 
**meta_spend_micros** | **float** |  | 
**meta_impressions** | **float** |  | 
**meta_clicks** | **float** |  | 
**realized_orders** | **float** |  | 
**realized_net_revenue_micros** | **float** |  | 
**meta_spend_share** | **float** |  | 
**realized_order_share** | **float** |  | 
**share_gap** | **float** |  | 
**absolute_share_gap** | **float** |  | 
**cost_per_realized_order_micros** | **float** |  | 
**cost_per_realized_order_unavailable_reason** | **str** |  | 
**roas** | **float** |  | 
**roas_unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.dayparting_day_of_month_response import DaypartingDayOfMonthResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DaypartingDayOfMonthResponse from a JSON string
dayparting_day_of_month_response_instance = DaypartingDayOfMonthResponse.from_json(json)
# print the JSON string representation of the object
print(DaypartingDayOfMonthResponse.to_json())

# convert the object into a dict
dayparting_day_of_month_response_dict = dayparting_day_of_month_response_instance.to_dict()
# create an instance of DaypartingDayOfMonthResponse from a dict
dayparting_day_of_month_response_from_dict = DaypartingDayOfMonthResponse.from_dict(dayparting_day_of_month_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


