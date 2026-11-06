# AmICitedWatermarkDetectionRunResponse

Detector-scoped result; it is not an AI-authorship judgment.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**workspace_id** | **str** |  | 
**status** | **str** |  | 
**detection_status** | **str** |  | [optional] 
**detected** | **bool** |  | [optional] 
**findings** | [**List[WatermarkFindingSchema]**](WatermarkFindingSchema.md) |  | [optional] 
**warnings** | **List[str]** |  | [optional] 
**errors** | **List[str]** |  | [optional] 
**error** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_watermark_detection_run_response import AmICitedWatermarkDetectionRunResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedWatermarkDetectionRunResponse from a JSON string
am_i_cited_watermark_detection_run_response_instance = AmICitedWatermarkDetectionRunResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedWatermarkDetectionRunResponse.to_json())

# convert the object into a dict
am_i_cited_watermark_detection_run_response_dict = am_i_cited_watermark_detection_run_response_instance.to_dict()
# create an instance of AmICitedWatermarkDetectionRunResponse from a dict
am_i_cited_watermark_detection_run_response_from_dict = AmICitedWatermarkDetectionRunResponse.from_dict(am_i_cited_watermark_detection_run_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


