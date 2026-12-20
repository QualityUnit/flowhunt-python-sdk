# AmICitedIssueScanAnswerCellResponse

One engine's answer to one showcase prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | 
**provider** | **str** |  | 
**status** | **str** |  | 
**sent_at** | **str** |  | [optional] 
**answered_at** | **str** |  | [optional] 
**mentioned** | **bool** |  | [optional] 
**position** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_issue_scan_answer_cell_response import AmICitedIssueScanAnswerCellResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIssueScanAnswerCellResponse from a JSON string
am_i_cited_issue_scan_answer_cell_response_instance = AmICitedIssueScanAnswerCellResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIssueScanAnswerCellResponse.to_json())

# convert the object into a dict
am_i_cited_issue_scan_answer_cell_response_dict = am_i_cited_issue_scan_answer_cell_response_instance.to_dict()
# create an instance of AmICitedIssueScanAnswerCellResponse from a dict
am_i_cited_issue_scan_answer_cell_response_from_dict = AmICitedIssueScanAnswerCellResponse.from_dict(am_i_cited_issue_scan_answer_cell_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


