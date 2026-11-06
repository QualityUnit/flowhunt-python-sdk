# DailyValueResponse

Serialize one dated chart observation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**value** | [**Value**](Value.md) |  | 

## Example

```python
from flowhunt.models.daily_value_response import DailyValueResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DailyValueResponse from a JSON string
daily_value_response_instance = DailyValueResponse.from_json(json)
# print the JSON string representation of the object
print(DailyValueResponse.to_json())

# convert the object into a dict
daily_value_response_dict = daily_value_response_instance.to_dict()
# create an instance of DailyValueResponse from a dict
daily_value_response_from_dict = DailyValueResponse.from_dict(daily_value_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


