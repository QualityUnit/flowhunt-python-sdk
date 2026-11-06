# AnnotationSparklineItemResponse

Measured metric trend and pace verdict for one annotation row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation_id** | **str** |  | 
**metric_key** | **str** |  | 
**metric_label** | **str** |  | 
**verdict** | **str** |  | 
**daily_series** | [**List[AnnotationSparklineDailyPointResponse]**](AnnotationSparklineDailyPointResponse.md) |  | 

## Example

```python
from flowhunt.models.annotation_sparkline_item_response import AnnotationSparklineItemResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationSparklineItemResponse from a JSON string
annotation_sparkline_item_response_instance = AnnotationSparklineItemResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationSparklineItemResponse.to_json())

# convert the object into a dict
annotation_sparkline_item_response_dict = annotation_sparkline_item_response_instance.to_dict()
# create an instance of AnnotationSparklineItemResponse from a dict
annotation_sparkline_item_response_from_dict = AnnotationSparklineItemResponse.from_dict(annotation_sparkline_item_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


