# AmICitedMonitoringProposalPrompt

One proposed prompt whose creation is forecast without persisting it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **str** |  | 
**country** | **str** |  | [optional] [default to 'US']

## Example

```python
from flowhunt.models.am_i_cited_monitoring_proposal_prompt import AmICitedMonitoringProposalPrompt

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMonitoringProposalPrompt from a JSON string
am_i_cited_monitoring_proposal_prompt_instance = AmICitedMonitoringProposalPrompt.from_json(json)
# print the JSON string representation of the object
print(AmICitedMonitoringProposalPrompt.to_json())

# convert the object into a dict
am_i_cited_monitoring_proposal_prompt_dict = am_i_cited_monitoring_proposal_prompt_instance.to_dict()
# create an instance of AmICitedMonitoringProposalPrompt from a dict
am_i_cited_monitoring_proposal_prompt_from_dict = AmICitedMonitoringProposalPrompt.from_dict(am_i_cited_monitoring_proposal_prompt_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


