# ClaritySegmentResponse

A Clarity channel, a device type or an AI assistant that sent visitors.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sessions** | **int** |  | 
**friction_rate** | **float** |  | 
**frustrated_sessions** | **int** |  | 
**scroll_depth** | **float** |  | 
**active_seconds** | **float** |  | 
**engagement_seconds** | **float** |  | 
**pages_per_session** | **float** |  | 
**name** | **str** | Clarity channel (e.g. AIPlatform), device (PC, Mobile, Tablet) or source host | 
**share** | **float** |  | 
**previous_sessions** | **int** |  | 
**is_ai** | **bool** |  | 

## Example

```python
from flowhunt.models.clarity_segment_response import ClaritySegmentResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ClaritySegmentResponse from a JSON string
clarity_segment_response_instance = ClaritySegmentResponse.from_json(json)
# print the JSON string representation of the object
print(ClaritySegmentResponse.to_json())

# convert the object into a dict
clarity_segment_response_dict = clarity_segment_response_instance.to_dict()
# create an instance of ClaritySegmentResponse from a dict
clarity_segment_response_from_dict = ClaritySegmentResponse.from_dict(clarity_segment_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


