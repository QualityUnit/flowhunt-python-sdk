# AmICitedMonitoringDeltaResponse

Change in forecast total and premium AI responses caused by a proposal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**responses** | **int** |  | 
**premium_responses** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_monitoring_delta_response import AmICitedMonitoringDeltaResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMonitoringDeltaResponse from a JSON string
am_i_cited_monitoring_delta_response_instance = AmICitedMonitoringDeltaResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedMonitoringDeltaResponse.to_json())

# convert the object into a dict
am_i_cited_monitoring_delta_response_dict = am_i_cited_monitoring_delta_response_instance.to_dict()
# create an instance of AmICitedMonitoringDeltaResponse from a dict
am_i_cited_monitoring_delta_response_from_dict = AmICitedMonitoringDeltaResponse.from_dict(am_i_cited_monitoring_delta_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


