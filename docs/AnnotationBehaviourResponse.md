# AnnotationBehaviourResponse

Visitor behaviour on the annotation's page, directory or domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **bool** | Whether Microsoft Clarity is connected | 
**event_date** | **date** |  | 
**scope_type** | **str** |  | 
**scope_value** | **str** |  | 
**baseline_start** | **date** |  | 
**baseline_end** | **date** |  | 
**post_start** | **date** |  | [optional] 
**post_end** | **date** |  | [optional] 
**baseline_days_stored** | **int** | Days with Clarity data before the change | [optional] [default to 0]
**post_days_stored** | **int** | Days with Clarity data since the change | [optional] [default to 0]
**metrics** | [**List[AnnotationBehaviourMetricResponse]**](AnnotationBehaviourMetricResponse.md) |  | 

## Example

```python
from flowhunt.models.annotation_behaviour_response import AnnotationBehaviourResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationBehaviourResponse from a JSON string
annotation_behaviour_response_instance = AnnotationBehaviourResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationBehaviourResponse.to_json())

# convert the object into a dict
annotation_behaviour_response_dict = annotation_behaviour_response_instance.to_dict()
# create an instance of AnnotationBehaviourResponse from a dict
annotation_behaviour_response_from_dict = AnnotationBehaviourResponse.from_dict(annotation_behaviour_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


