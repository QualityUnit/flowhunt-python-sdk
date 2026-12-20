# AmICitedAgentRunQuotaResponse

This month's audit agent runs; a null limit is unlimited.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**used** | **int** |  | 
**limit** | **int** |  | [optional] 
**resets_at** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_agent_run_quota_response import AmICitedAgentRunQuotaResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAgentRunQuotaResponse from a JSON string
am_i_cited_agent_run_quota_response_instance = AmICitedAgentRunQuotaResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAgentRunQuotaResponse.to_json())

# convert the object into a dict
am_i_cited_agent_run_quota_response_dict = am_i_cited_agent_run_quota_response_instance.to_dict()
# create an instance of AmICitedAgentRunQuotaResponse from a dict
am_i_cited_agent_run_quota_response_from_dict = AmICitedAgentRunQuotaResponse.from_dict(am_i_cited_agent_run_quota_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


