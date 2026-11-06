# AmICitedUsageResponse

Plan, billing mode and per-feature usage for the current monthly period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**plan** | [**SubscriptionPlan**](SubscriptionPlan.md) |  | 
**billing_mode** | **str** |  | 
**period_start** | **datetime** |  | 
**period_end** | **datetime** |  | 
**features** | [**List[AmICitedUsageFeatureResponse]**](AmICitedUsageFeatureResponse.md) |  | 
**credit_spend** | [**AmICitedCreditSpendResponse**](AmICitedCreditSpendResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_usage_response import AmICitedUsageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUsageResponse from a JSON string
am_i_cited_usage_response_instance = AmICitedUsageResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedUsageResponse.to_json())

# convert the object into a dict
am_i_cited_usage_response_dict = am_i_cited_usage_response_instance.to_dict()
# create an instance of AmICitedUsageResponse from a dict
am_i_cited_usage_response_from_dict = AmICitedUsageResponse.from_dict(am_i_cited_usage_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


