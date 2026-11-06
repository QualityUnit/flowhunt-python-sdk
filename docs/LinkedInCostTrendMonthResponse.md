# LinkedInCostTrendMonthResponse

Carry one month's delivery costs, indices, and exchange-rate effect.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**month** | **str** |  | 
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**cpm_micros** | **float** |  | 
**cpc_micros** | **float** |  | 
**ctr** | **float** |  | 
**cpm_index** | **float** |  | 
**cpc_index** | **float** |  | 
**yoy_cpm_change** | **float** |  | 
**yoy_cpc_change** | **float** |  | 
**avg_fx_rate** | **float** |  | 
**spend_at_base_rate_micros** | **int** |  | 
**fx_effect_micros** | **int** |  | 

## Example

```python
from flowhunt.models.linked_in_cost_trend_month_response import LinkedInCostTrendMonthResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInCostTrendMonthResponse from a JSON string
linked_in_cost_trend_month_response_instance = LinkedInCostTrendMonthResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInCostTrendMonthResponse.to_json())

# convert the object into a dict
linked_in_cost_trend_month_response_dict = linked_in_cost_trend_month_response_instance.to_dict()
# create an instance of LinkedInCostTrendMonthResponse from a dict
linked_in_cost_trend_month_response_from_dict = LinkedInCostTrendMonthResponse.from_dict(linked_in_cost_trend_month_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


