# AmICitedIssueResponse

One issue of a domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**issue_id** | **str** |  | 
**domain_id** | **str** |  | 
**fingerprint** | **str** |  | 
**kind** | [**IssueKind**](IssueKind.md) |  | 
**title** | **str** |  | 
**body** | **str** |  | 
**report** | **str** |  | 
**priority** | [**IssuePriority**](IssuePriority.md) |  | 
**effort** | [**IssueEffort**](IssueEffort.md) |  | [optional] 
**status** | [**IssueStatus**](IssueStatus.md) |  | 
**resolution** | [**IssueResolution**](IssueResolution.md) |  | [optional] 
**session_id** | **str** |  | [optional] 
**first_seen_at** | **str** |  | 
**last_seen_at** | **str** |  | 
**resolved_at** | **str** |  | [optional] 
**updated_at** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_issue_response import AmICitedIssueResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIssueResponse from a JSON string
am_i_cited_issue_response_instance = AmICitedIssueResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIssueResponse.to_json())

# convert the object into a dict
am_i_cited_issue_response_dict = am_i_cited_issue_response_instance.to_dict()
# create an instance of AmICitedIssueResponse from a dict
am_i_cited_issue_response_from_dict = AmICitedIssueResponse.from_dict(am_i_cited_issue_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


