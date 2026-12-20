# AnchorSearchAnalysisResponse

Stable wire contract for anchor-analysis lifecycle and results.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**analysis_id** | **str** |  | 
**status** | **str** |  | 
**created_at** | **str** |  | 
**expires_at** | **str** |  | 
**scope** | **str** |  | 
**match_mode** | **str** |  | 
**metric_period** | [**AnchorSearchMetricPeriod**](AnchorSearchMetricPeriod.md) |  | 
**graph_snapshot** | [**AnchorSearchGraphSnapshot**](AnchorSearchGraphSnapshot.md) |  | 
**coverage** | [**AnchorSearchCoverage**](AnchorSearchCoverage.md) |  | 
**summaries** | [**List[AnchorSearchSummary]**](AnchorSearchSummary.md) |  | [optional] 
**scatter** | [**AnchorSearchScatter**](AnchorSearchScatter.md) |  | 
**density** | [**AnchorSearchDensity**](AnchorSearchDensity.md) |  | 
**rows** | [**AnchorSearchRows**](AnchorSearchRows.md) |  | 
**error_code** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.anchor_search_analysis_response import AnchorSearchAnalysisResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnchorSearchAnalysisResponse from a JSON string
anchor_search_analysis_response_instance = AnchorSearchAnalysisResponse.from_json(json)
# print the JSON string representation of the object
print(AnchorSearchAnalysisResponse.to_json())

# convert the object into a dict
anchor_search_analysis_response_dict = anchor_search_analysis_response_instance.to_dict()
# create an instance of AnchorSearchAnalysisResponse from a dict
anchor_search_analysis_response_from_dict = AnchorSearchAnalysisResponse.from_dict(anchor_search_analysis_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


