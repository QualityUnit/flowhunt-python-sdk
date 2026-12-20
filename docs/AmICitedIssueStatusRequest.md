# AmICitedIssueStatusRequest

The new state of an issue and/or the chat session working on it.  ``session_id`` null unlinks the session; leaving it out keeps the link.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**IssueStatus**](IssueStatus.md) |  | [optional] 
**session_id** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_issue_status_request import AmICitedIssueStatusRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIssueStatusRequest from a JSON string
am_i_cited_issue_status_request_instance = AmICitedIssueStatusRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedIssueStatusRequest.to_json())

# convert the object into a dict
am_i_cited_issue_status_request_dict = am_i_cited_issue_status_request_instance.to_dict()
# create an instance of AmICitedIssueStatusRequest from a dict
am_i_cited_issue_status_request_from_dict = AmICitedIssueStatusRequest.from_dict(am_i_cited_issue_status_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


