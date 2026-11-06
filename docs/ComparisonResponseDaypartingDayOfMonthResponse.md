# ComparisonResponseDaypartingDayOfMonthResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**DaypartingDayOfMonthResponse**](DaypartingDayOfMonthResponse.md) |  | 
**previous** | [**DaypartingDayOfMonthResponse**](DaypartingDayOfMonthResponse.md) |  | 
**changes** | **Dict[str, float]** |  | 
**status** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.comparison_response_dayparting_day_of_month_response import ComparisonResponseDaypartingDayOfMonthResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ComparisonResponseDaypartingDayOfMonthResponse from a JSON string
comparison_response_dayparting_day_of_month_response_instance = ComparisonResponseDaypartingDayOfMonthResponse.from_json(json)
# print the JSON string representation of the object
print(ComparisonResponseDaypartingDayOfMonthResponse.to_json())

# convert the object into a dict
comparison_response_dayparting_day_of_month_response_dict = comparison_response_dayparting_day_of_month_response_instance.to_dict()
# create an instance of ComparisonResponseDaypartingDayOfMonthResponse from a dict
comparison_response_dayparting_day_of_month_response_from_dict = ComparisonResponseDaypartingDayOfMonthResponse.from_dict(comparison_response_dayparting_day_of_month_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


