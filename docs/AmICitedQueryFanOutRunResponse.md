# AmICitedQueryFanOutRunResponse

A free Query Fan-Out — the same shape while running and once done.  There is no per-item progress to report (the work is a single flow call), so the client polls ``status`` alone and renders ``queries`` when it lands.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**workspace_id** | **str** |  | 
**query** | **str** |  | 
**status** | **str** |  | 
**queries** | [**List[FanOutQuerySchema]**](FanOutQuerySchema.md) |  | [optional] 
**error** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_query_fan_out_run_response import AmICitedQueryFanOutRunResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedQueryFanOutRunResponse from a JSON string
am_i_cited_query_fan_out_run_response_instance = AmICitedQueryFanOutRunResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedQueryFanOutRunResponse.to_json())

# convert the object into a dict
am_i_cited_query_fan_out_run_response_dict = am_i_cited_query_fan_out_run_response_instance.to_dict()
# create an instance of AmICitedQueryFanOutRunResponse from a dict
am_i_cited_query_fan_out_run_response_from_dict = AmICitedQueryFanOutRunResponse.from_dict(am_i_cited_query_fan_out_run_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


