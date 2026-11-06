# DeliveryDailyCountResponse

One day of dispatch outcomes, for the history console's chart.  Quiet days arrive as rows of zeroes, so the chart's time axis covers the real span of the data rather than compressing it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**sent** | **int** |  | [optional] [default to 0]
**failed** | **int** |  | [optional] [default to 0]
**suppressed** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.delivery_daily_count_response import DeliveryDailyCountResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DeliveryDailyCountResponse from a JSON string
delivery_daily_count_response_instance = DeliveryDailyCountResponse.from_json(json)
# print the JSON string representation of the object
print(DeliveryDailyCountResponse.to_json())

# convert the object into a dict
delivery_daily_count_response_dict = delivery_daily_count_response_instance.to_dict()
# create an instance of DeliveryDailyCountResponse from a dict
delivery_daily_count_response_from_dict = DeliveryDailyCountResponse.from_dict(delivery_daily_count_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


