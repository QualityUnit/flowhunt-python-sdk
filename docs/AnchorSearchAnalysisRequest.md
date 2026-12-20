# AnchorSearchAnalysisRequest

Validated filters for explicitly starting an anchor analysis.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**since** | **date** |  | 
**until** | **date** |  | 
**link_scope** | [**AnchorSearchLinkScope**](AnchorSearchLinkScope.md) |  | [optional] 
**include_approximate** | **bool** |  | [optional] [default to False]
**countries** | **List[str]** |  | [optional] 
**devices** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.anchor_search_analysis_request import AnchorSearchAnalysisRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AnchorSearchAnalysisRequest from a JSON string
anchor_search_analysis_request_instance = AnchorSearchAnalysisRequest.from_json(json)
# print the JSON string representation of the object
print(AnchorSearchAnalysisRequest.to_json())

# convert the object into a dict
anchor_search_analysis_request_dict = anchor_search_analysis_request_instance.to_dict()
# create an instance of AnchorSearchAnalysisRequest from a dict
anchor_search_analysis_request_from_dict = AnchorSearchAnalysisRequest.from_dict(anchor_search_analysis_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


