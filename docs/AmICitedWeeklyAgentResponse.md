# AmICitedWeeklyAgentResponse

The domain's weekly content-plan agent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scheduled_prompt_id** | **str** |  | 
**status** | **str** |  | 
**paused_reason** | **str** |  | [optional] 
**next_run_at** | **str** |  | [optional] 
**last_run_at** | **str** |  | [optional] 
**current_run** | [**AmICitedWeeklyAgentRunResponse**](AmICitedWeeklyAgentRunResponse.md) |  | [optional] 
**last_run** | [**AmICitedWeeklyAgentRunResponse**](AmICitedWeeklyAgentRunResponse.md) |  | [optional] 
**run_quota** | [**AmICitedAgentRunQuotaResponse**](AmICitedAgentRunQuotaResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_weekly_agent_response import AmICitedWeeklyAgentResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedWeeklyAgentResponse from a JSON string
am_i_cited_weekly_agent_response_instance = AmICitedWeeklyAgentResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedWeeklyAgentResponse.to_json())

# convert the object into a dict
am_i_cited_weekly_agent_response_dict = am_i_cited_weekly_agent_response_instance.to_dict()
# create an instance of AmICitedWeeklyAgentResponse from a dict
am_i_cited_weekly_agent_response_from_dict = AmICitedWeeklyAgentResponse.from_dict(am_i_cited_weekly_agent_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


