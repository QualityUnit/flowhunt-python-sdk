# CannibalizationDayCountResponse

How many of one day's queries had more than one of our URLs ranking.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**cannibalized_queries** | **int** |  | 
**total_queries** | **int** |  | 

## Example

```python
from flowhunt.models.cannibalization_day_count_response import CannibalizationDayCountResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CannibalizationDayCountResponse from a JSON string
cannibalization_day_count_response_instance = CannibalizationDayCountResponse.from_json(json)
# print the JSON string representation of the object
print(CannibalizationDayCountResponse.to_json())

# convert the object into a dict
cannibalization_day_count_response_dict = cannibalization_day_count_response_instance.to_dict()
# create an instance of CannibalizationDayCountResponse from a dict
cannibalization_day_count_response_from_dict = CannibalizationDayCountResponse.from_dict(cannibalization_day_count_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


