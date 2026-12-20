# AmICitedIssueScanStageResponse

Progress of one scan stage.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | 
**status** | **str** |  | 
**done** | **int** |  | [optional] 
**total** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_issue_scan_stage_response import AmICitedIssueScanStageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIssueScanStageResponse from a JSON string
am_i_cited_issue_scan_stage_response_instance = AmICitedIssueScanStageResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIssueScanStageResponse.to_json())

# convert the object into a dict
am_i_cited_issue_scan_stage_response_dict = am_i_cited_issue_scan_stage_response_instance.to_dict()
# create an instance of AmICitedIssueScanStageResponse from a dict
am_i_cited_issue_scan_stage_response_from_dict = AmICitedIssueScanStageResponse.from_dict(am_i_cited_issue_scan_stage_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


