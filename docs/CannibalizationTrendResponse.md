# CannibalizationTrendResponse

The daily counts behind the report's chart.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | [**WarehousePlatform**](WarehousePlatform.md) |  | 
**date_range** | [**CannibalizationDateRangeResponse**](CannibalizationDateRangeResponse.md) |  | 
**days** | [**List[CannibalizationDayCountResponse]**](CannibalizationDayCountResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.cannibalization_trend_response import CannibalizationTrendResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CannibalizationTrendResponse from a JSON string
cannibalization_trend_response_instance = CannibalizationTrendResponse.from_json(json)
# print the JSON string representation of the object
print(CannibalizationTrendResponse.to_json())

# convert the object into a dict
cannibalization_trend_response_dict = cannibalization_trend_response_instance.to_dict()
# create an instance of CannibalizationTrendResponse from a dict
cannibalization_trend_response_from_dict = CannibalizationTrendResponse.from_dict(cannibalization_trend_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


