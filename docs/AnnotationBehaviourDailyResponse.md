# AnnotationBehaviourDailyResponse

One day of a behaviour metric on the annotated scope and the rest.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**value** | **str** |  | [optional] 
**reference_value** | **str** | The rest of the domain, for the same metric | [optional] 

## Example

```python
from flowhunt.models.annotation_behaviour_daily_response import AnnotationBehaviourDailyResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationBehaviourDailyResponse from a JSON string
annotation_behaviour_daily_response_instance = AnnotationBehaviourDailyResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationBehaviourDailyResponse.to_json())

# convert the object into a dict
annotation_behaviour_daily_response_dict = annotation_behaviour_daily_response_instance.to_dict()
# create an instance of AnnotationBehaviourDailyResponse from a dict
annotation_behaviour_daily_response_from_dict = AnnotationBehaviourDailyResponse.from_dict(annotation_behaviour_daily_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


