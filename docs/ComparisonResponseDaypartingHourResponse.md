# ComparisonResponseDaypartingHourResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**DaypartingHourResponse**](DaypartingHourResponse.md) |  | 
**previous** | [**DaypartingHourResponse**](DaypartingHourResponse.md) |  | 
**changes** | **Dict[str, float]** |  | 
**status** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.comparison_response_dayparting_hour_response import ComparisonResponseDaypartingHourResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ComparisonResponseDaypartingHourResponse from a JSON string
comparison_response_dayparting_hour_response_instance = ComparisonResponseDaypartingHourResponse.from_json(json)
# print the JSON string representation of the object
print(ComparisonResponseDaypartingHourResponse.to_json())

# convert the object into a dict
comparison_response_dayparting_hour_response_dict = comparison_response_dayparting_hour_response_instance.to_dict()
# create an instance of ComparisonResponseDaypartingHourResponse from a dict
comparison_response_dayparting_hour_response_from_dict = ComparisonResponseDaypartingHourResponse.from_dict(comparison_response_dayparting_hour_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


