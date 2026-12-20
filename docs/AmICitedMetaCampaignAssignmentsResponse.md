# AmICitedMetaCampaignAssignmentsResponse

The mapped accounts' campaigns under the saved or a proposed scope.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | [**AmICitedMetaCampaignScope**](AmICitedMetaCampaignScope.md) |  | [optional] 
**domain_host** | **str** |  | [optional] 
**campaigns** | [**List[AmICitedMetaCampaignAssignment]**](AmICitedMetaCampaignAssignment.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_meta_campaign_assignments_response import AmICitedMetaCampaignAssignmentsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMetaCampaignAssignmentsResponse from a JSON string
am_i_cited_meta_campaign_assignments_response_instance = AmICitedMetaCampaignAssignmentsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedMetaCampaignAssignmentsResponse.to_json())

# convert the object into a dict
am_i_cited_meta_campaign_assignments_response_dict = am_i_cited_meta_campaign_assignments_response_instance.to_dict()
# create an instance of AmICitedMetaCampaignAssignmentsResponse from a dict
am_i_cited_meta_campaign_assignments_response_from_dict = AmICitedMetaCampaignAssignmentsResponse.from_dict(am_i_cited_meta_campaign_assignments_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


