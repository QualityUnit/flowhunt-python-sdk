# DaypartingWeekdayHourResponse

Carry one present weekday-hour cell and its effectiveness values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**weekday** | **int** |  | 
**hour_of_day** | **int** |  | 
**meta_spend_micros** | **int** |  | 
**realized_orders** | **int** |  | 
**realized_net_revenue_micros** | **int** |  | 
**cost_per_realized_order_micros** | **float** |  | 
**cost_per_realized_order_unavailable_reason** | **str** |  | 
**roas** | **float** |  | 
**roas_unavailable_reason** | **str** |  | 
**orders_per_thousand_impressions** | **float** |  | 
**orders_per_thousand_impressions_unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.dayparting_weekday_hour_response import DaypartingWeekdayHourResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DaypartingWeekdayHourResponse from a JSON string
dayparting_weekday_hour_response_instance = DaypartingWeekdayHourResponse.from_json(json)
# print the JSON string representation of the object
print(DaypartingWeekdayHourResponse.to_json())

# convert the object into a dict
dayparting_weekday_hour_response_dict = dayparting_weekday_hour_response_instance.to_dict()
# create an instance of DaypartingWeekdayHourResponse from a dict
dayparting_weekday_hour_response_from_dict = DaypartingWeekdayHourResponse.from_dict(dayparting_weekday_hour_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


