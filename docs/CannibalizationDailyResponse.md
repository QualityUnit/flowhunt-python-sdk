# CannibalizationDailyResponse

One URL's weighted daily position and leader state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**position** | **float** |  | 
**impressions** | **int** |  | 
**is_top** | **bool** |  | 

## Example

```python
from flowhunt.models.cannibalization_daily_response import CannibalizationDailyResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CannibalizationDailyResponse from a JSON string
cannibalization_daily_response_instance = CannibalizationDailyResponse.from_json(json)
# print the JSON string representation of the object
print(CannibalizationDailyResponse.to_json())

# convert the object into a dict
cannibalization_daily_response_dict = cannibalization_daily_response_instance.to_dict()
# create an instance of CannibalizationDailyResponse from a dict
cannibalization_daily_response_from_dict = CannibalizationDailyResponse.from_dict(cannibalization_daily_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


