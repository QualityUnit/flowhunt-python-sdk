# AmICitedMonitoringProjectedAllowanceResponse

Total and premium AI-response allowances projected to the period end.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**responses** | [**AmICitedMonitoringProjectedAllowanceItem**](AmICitedMonitoringProjectedAllowanceItem.md) |  | 
**premium_responses** | [**AmICitedMonitoringProjectedAllowanceItem**](AmICitedMonitoringProjectedAllowanceItem.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_monitoring_projected_allowance_response import AmICitedMonitoringProjectedAllowanceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMonitoringProjectedAllowanceResponse from a JSON string
am_i_cited_monitoring_projected_allowance_response_instance = AmICitedMonitoringProjectedAllowanceResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedMonitoringProjectedAllowanceResponse.to_json())

# convert the object into a dict
am_i_cited_monitoring_projected_allowance_response_dict = am_i_cited_monitoring_projected_allowance_response_instance.to_dict()
# create an instance of AmICitedMonitoringProjectedAllowanceResponse from a dict
am_i_cited_monitoring_projected_allowance_response_from_dict = AmICitedMonitoringProjectedAllowanceResponse.from_dict(am_i_cited_monitoring_projected_allowance_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


