# DaypartingResponse

Preserve why realized order share may be unavailable across hours.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**realized_order_share_unavailable_reason** | **str** |  | 
**hours** | [**List[DaypartingHourResponse]**](DaypartingHourResponse.md) |  | 
**weekday_hours** | [**List[DaypartingWeekdayHourResponse]**](DaypartingWeekdayHourResponse.md) |  | 
**days_of_month** | [**List[DaypartingDayOfMonthResponse]**](DaypartingDayOfMonthResponse.md) |  | 
**filter_options** | [**MetaFilterOptionsResponse**](MetaFilterOptionsResponse.md) |  | 
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] 
**hour_comparisons** | [**List[ComparisonResponseDaypartingHourResponse]**](ComparisonResponseDaypartingHourResponse.md) |  | [optional] 
**day_of_month_comparisons** | [**List[ComparisonResponseDaypartingDayOfMonthResponse]**](ComparisonResponseDaypartingDayOfMonthResponse.md) |  | [optional] 
**day_of_month_comparison_unavailable_reason** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.dayparting_response import DaypartingResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DaypartingResponse from a JSON string
dayparting_response_instance = DaypartingResponse.from_json(json)
# print the JSON string representation of the object
print(DaypartingResponse.to_json())

# convert the object into a dict
dayparting_response_dict = dayparting_response_instance.to_dict()
# create an instance of DaypartingResponse from a dict
dayparting_response_from_dict = DaypartingResponse.from_dict(dayparting_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


