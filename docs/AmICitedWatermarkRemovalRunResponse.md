# AmICitedWatermarkRemovalRunResponse

Reviewable transformed text; completion does not prove universal removal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**workspace_id** | **str** |  | 
**status** | **str** |  | 
**transformed_text** | **str** |  | [optional] 
**transformation_status** | **str** |  | [optional] 
**changed** | **bool** |  | [optional] 
**verification_status** | **str** |  | [optional] 
**warnings** | **List[str]** |  | [optional] 
**errors** | **List[str]** |  | [optional] 
**error** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_watermark_removal_run_response import AmICitedWatermarkRemovalRunResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedWatermarkRemovalRunResponse from a JSON string
am_i_cited_watermark_removal_run_response_instance = AmICitedWatermarkRemovalRunResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedWatermarkRemovalRunResponse.to_json())

# convert the object into a dict
am_i_cited_watermark_removal_run_response_dict = am_i_cited_watermark_removal_run_response_instance.to_dict()
# create an instance of AmICitedWatermarkRemovalRunResponse from a dict
am_i_cited_watermark_removal_run_response_from_dict = AmICitedWatermarkRemovalRunResponse.from_dict(am_i_cited_watermark_removal_run_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


