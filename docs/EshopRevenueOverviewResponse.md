# EshopRevenueOverviewResponse

Serialize current and prior revenue as separate currency buckets.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | 
**current** | [**List[CurrencyValueResponse]**](CurrencyValueResponse.md) |  | [optional] 
**previous** | [**List[CurrencyValueResponse]**](CurrencyValueResponse.md) |  | [optional] 
**current_start** | **date** |  | [optional] 
**current_end** | **date** |  | [optional] 
**previous_start** | **date** |  | [optional] 
**previous_end** | **date** |  | [optional] 
**current_complete** | **bool** |  | [optional] [default to False]
**previous_complete** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.eshop_revenue_overview_response import EshopRevenueOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of EshopRevenueOverviewResponse from a JSON string
eshop_revenue_overview_response_instance = EshopRevenueOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(EshopRevenueOverviewResponse.to_json())

# convert the object into a dict
eshop_revenue_overview_response_dict = eshop_revenue_overview_response_instance.to_dict()
# create an instance of EshopRevenueOverviewResponse from a dict
eshop_revenue_overview_response_from_dict = EshopRevenueOverviewResponse.from_dict(eshop_revenue_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


