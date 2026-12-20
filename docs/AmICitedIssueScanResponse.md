# AmICitedIssueScanResponse

The domain's latest first-run scan, with what each stage found so far.  Stage keys, in rail order: discover, pages, speed, agent_access, ai_answers, google, agent, score. Each detail is null until its stage measured something.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 
**visibility_only** | **bool** |  | [optional] [default to False]
**started_at** | **str** |  | 
**updated_at** | **str** |  | 
**finished_at** | **str** |  | [optional] 
**stages** | [**List[AmICitedIssueScanStageResponse]**](AmICitedIssueScanStageResponse.md) |  | 
**discover** | [**IssueScanDiscover**](IssueScanDiscover.md) |  | [optional] 
**pages** | [**IssueScanPages**](IssueScanPages.md) |  | [optional] 
**speed** | [**IssueScanSpeed**](IssueScanSpeed.md) |  | [optional] 
**agent_access** | [**IssueScanAgentAccess**](IssueScanAgentAccess.md) |  | [optional] 
**ai_answers** | [**AmICitedIssueScanAiAnswersResponse**](AmICitedIssueScanAiAnswersResponse.md) |  | [optional] 
**google** | [**IssueScanGoogle**](IssueScanGoogle.md) |  | [optional] 
**agent** | [**IssueScanAgent**](IssueScanAgent.md) |  | [optional] 
**score** | [**IssueScanScore**](IssueScanScore.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_issue_scan_response import AmICitedIssueScanResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIssueScanResponse from a JSON string
am_i_cited_issue_scan_response_instance = AmICitedIssueScanResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIssueScanResponse.to_json())

# convert the object into a dict
am_i_cited_issue_scan_response_dict = am_i_cited_issue_scan_response_instance.to_dict()
# create an instance of AmICitedIssueScanResponse from a dict
am_i_cited_issue_scan_response_from_dict = AmICitedIssueScanResponse.from_dict(am_i_cited_issue_scan_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


