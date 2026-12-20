# AmICitedWeeklyAgentRunResponse

One agent run; `session_id` is its chat thread once it launched.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**status** | **str** |  | 
**started_at** | **str** |  | [optional] 
**session_id** | **str** |  | [optional] 
**finished_at** | **str** |  | [optional] 
**outcome** | **str** |  | [optional] 
**headline** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_weekly_agent_run_response import AmICitedWeeklyAgentRunResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedWeeklyAgentRunResponse from a JSON string
am_i_cited_weekly_agent_run_response_instance = AmICitedWeeklyAgentRunResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedWeeklyAgentRunResponse.to_json())

# convert the object into a dict
am_i_cited_weekly_agent_run_response_dict = am_i_cited_weekly_agent_run_response_instance.to_dict()
# create an instance of AmICitedWeeklyAgentRunResponse from a dict
am_i_cited_weekly_agent_run_response_from_dict = AmICitedWeeklyAgentRunResponse.from_dict(am_i_cited_weekly_agent_run_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


