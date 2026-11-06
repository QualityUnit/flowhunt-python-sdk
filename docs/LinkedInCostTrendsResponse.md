# LinkedInCostTrendsResponse

Carry monthly LinkedIn cost indices and isolated FX movement.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] 
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**account_currency_code** | **str** |  | 
**months** | [**List[LinkedInCostTrendMonthResponse]**](LinkedInCostTrendMonthResponse.md) |  | 
**base_month** | **str** |  | 

## Example

```python
from flowhunt.models.linked_in_cost_trends_response import LinkedInCostTrendsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInCostTrendsResponse from a JSON string
linked_in_cost_trends_response_instance = LinkedInCostTrendsResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInCostTrendsResponse.to_json())

# convert the object into a dict
linked_in_cost_trends_response_dict = linked_in_cost_trends_response_instance.to_dict()
# create an instance of LinkedInCostTrendsResponse from a dict
linked_in_cost_trends_response_from_dict = LinkedInCostTrendsResponse.from_dict(linked_in_cost_trends_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


