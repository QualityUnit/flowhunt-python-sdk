# AmICitedIssueWeeklyAgentRequest

The domain whose weekly agent to turn on and the browser's timezone.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** |  | 
**timezone** | **str** |  | [optional] [default to 'UTC']

## Example

```python
from flowhunt.models.am_i_cited_issue_weekly_agent_request import AmICitedIssueWeeklyAgentRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIssueWeeklyAgentRequest from a JSON string
am_i_cited_issue_weekly_agent_request_instance = AmICitedIssueWeeklyAgentRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedIssueWeeklyAgentRequest.to_json())

# convert the object into a dict
am_i_cited_issue_weekly_agent_request_dict = am_i_cited_issue_weekly_agent_request_instance.to_dict()
# create an instance of AmICitedIssueWeeklyAgentRequest from a dict
am_i_cited_issue_weekly_agent_request_from_dict = AmICitedIssueWeeklyAgentRequest.from_dict(am_i_cited_issue_weekly_agent_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


