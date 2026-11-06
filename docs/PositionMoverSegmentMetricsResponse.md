# PositionMoverSegmentMetricsResponse

Counts and weighted shared-entity positions for one segment bucket.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**segment_value** | **str** |  | 
**gained_count** | **int** |  | 
**lost_count** | **int** |  | 
**unchanged_count** | **int** |  | 
**entered_count** | **int** |  | 
**left_count** | **int** |  | 
**previous_position** | **float** |  | 
**current_position** | **float** |  | 
**total_impressions** | **int** |  | 

## Example

```python
from flowhunt.models.position_mover_segment_metrics_response import PositionMoverSegmentMetricsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PositionMoverSegmentMetricsResponse from a JSON string
position_mover_segment_metrics_response_instance = PositionMoverSegmentMetricsResponse.from_json(json)
# print the JSON string representation of the object
print(PositionMoverSegmentMetricsResponse.to_json())

# convert the object into a dict
position_mover_segment_metrics_response_dict = position_mover_segment_metrics_response_instance.to_dict()
# create an instance of PositionMoverSegmentMetricsResponse from a dict
position_mover_segment_metrics_response_from_dict = PositionMoverSegmentMetricsResponse.from_dict(position_mover_segment_metrics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


