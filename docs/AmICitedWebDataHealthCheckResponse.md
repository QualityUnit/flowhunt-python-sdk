# AmICitedWebDataHealthCheckResponse

One latest daily check execution retained in history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**check_date** | **date** |  | 
**check_name** | **str** |  | 
**status** | **str** |  | 
**observed** | **float** |  | 
**expected** | **float** |  | 
**delta** | **float** |  | 
**tolerance** | **float** |  | 
**detail** | **str** |  | 
**checked_at** | **datetime** |  | 
**stale** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_web_data_health_check_response import AmICitedWebDataHealthCheckResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedWebDataHealthCheckResponse from a JSON string
am_i_cited_web_data_health_check_response_instance = AmICitedWebDataHealthCheckResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedWebDataHealthCheckResponse.to_json())

# convert the object into a dict
am_i_cited_web_data_health_check_response_dict = am_i_cited_web_data_health_check_response_instance.to_dict()
# create an instance of AmICitedWebDataHealthCheckResponse from a dict
am_i_cited_web_data_health_check_response_from_dict = AmICitedWebDataHealthCheckResponse.from_dict(am_i_cited_web_data_health_check_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


