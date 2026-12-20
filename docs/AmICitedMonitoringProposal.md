# AmICitedMonitoringProposal

Rows affected by a monitoring preview.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** |  | 
**scope** | **str** |  | [optional] 
**prompt_ids** | **List[str]** |  | [optional] 
**prompts** | [**List[AmICitedMonitoringProposalPrompt]**](AmICitedMonitoringProposalPrompt.md) |  | [optional] 
**update_duplicates** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_monitoring_proposal import AmICitedMonitoringProposal

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMonitoringProposal from a JSON string
am_i_cited_monitoring_proposal_instance = AmICitedMonitoringProposal.from_json(json)
# print the JSON string representation of the object
print(AmICitedMonitoringProposal.to_json())

# convert the object into a dict
am_i_cited_monitoring_proposal_dict = am_i_cited_monitoring_proposal_instance.to_dict()
# create an instance of AmICitedMonitoringProposal from a dict
am_i_cited_monitoring_proposal_from_dict = AmICitedMonitoringProposal.from_dict(am_i_cited_monitoring_proposal_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


