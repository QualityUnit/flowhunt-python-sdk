# AmICitedWebDataHealthResponse

Latest checks plus the all-days fail-closed report gate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checks** | [**List[AmICitedWebDataHealthCheckResponse]**](AmICitedWebDataHealthCheckResponse.md) |  | 
**health** | [**AmICitedReportHealthResponse**](AmICitedReportHealthResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_web_data_health_response import AmICitedWebDataHealthResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedWebDataHealthResponse from a JSON string
am_i_cited_web_data_health_response_instance = AmICitedWebDataHealthResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedWebDataHealthResponse.to_json())

# convert the object into a dict
am_i_cited_web_data_health_response_dict = am_i_cited_web_data_health_response_instance.to_dict()
# create an instance of AmICitedWebDataHealthResponse from a dict
am_i_cited_web_data_health_response_from_dict = AmICitedWebDataHealthResponse.from_dict(am_i_cited_web_data_health_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


