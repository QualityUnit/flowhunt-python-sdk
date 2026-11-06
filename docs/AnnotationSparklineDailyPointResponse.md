# AnnotationSparklineDailyPointResponse

One nullable daily value in a compact table sparkline.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**value** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.annotation_sparkline_daily_point_response import AnnotationSparklineDailyPointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationSparklineDailyPointResponse from a JSON string
annotation_sparkline_daily_point_response_instance = AnnotationSparklineDailyPointResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationSparklineDailyPointResponse.to_json())

# convert the object into a dict
annotation_sparkline_daily_point_response_dict = annotation_sparkline_daily_point_response_instance.to_dict()
# create an instance of AnnotationSparklineDailyPointResponse from a dict
annotation_sparkline_daily_point_response_from_dict = AnnotationSparklineDailyPointResponse.from_dict(annotation_sparkline_daily_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


