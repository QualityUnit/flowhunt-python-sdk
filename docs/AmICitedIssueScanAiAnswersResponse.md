# AmICitedIssueScanAiAnswersResponse

The showcase prompts and their answer grid.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompts** | [**List[IssueScanPrompt]**](IssueScanPrompt.md) |  | 
**cells** | [**List[AmICitedIssueScanAnswerCellResponse]**](AmICitedIssueScanAnswerCellResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_issue_scan_ai_answers_response import AmICitedIssueScanAiAnswersResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIssueScanAiAnswersResponse from a JSON string
am_i_cited_issue_scan_ai_answers_response_instance = AmICitedIssueScanAiAnswersResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIssueScanAiAnswersResponse.to_json())

# convert the object into a dict
am_i_cited_issue_scan_ai_answers_response_dict = am_i_cited_issue_scan_ai_answers_response_instance.to_dict()
# create an instance of AmICitedIssueScanAiAnswersResponse from a dict
am_i_cited_issue_scan_ai_answers_response_from_dict = AmICitedIssueScanAiAnswersResponse.from_dict(am_i_cited_issue_scan_ai_answers_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


