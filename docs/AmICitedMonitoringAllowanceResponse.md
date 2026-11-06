# AmICitedMonitoringAllowanceResponse

Current total and premium AI-response allowances.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**responses** | [**AmICitedMonitoringAllowanceItem**](AmICitedMonitoringAllowanceItem.md) |  | 
**premium_responses** | [**AmICitedMonitoringAllowanceItem**](AmICitedMonitoringAllowanceItem.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_monitoring_allowance_response import AmICitedMonitoringAllowanceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMonitoringAllowanceResponse from a JSON string
am_i_cited_monitoring_allowance_response_instance = AmICitedMonitoringAllowanceResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedMonitoringAllowanceResponse.to_json())

# convert the object into a dict
am_i_cited_monitoring_allowance_response_dict = am_i_cited_monitoring_allowance_response_instance.to_dict()
# create an instance of AmICitedMonitoringAllowanceResponse from a dict
am_i_cited_monitoring_allowance_response_from_dict = AmICitedMonitoringAllowanceResponse.from_dict(am_i_cited_monitoring_allowance_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


