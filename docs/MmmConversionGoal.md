# MmmConversionGoal

Which conversion or event a model counts, and what one is worth.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | **str** |  | 
**conversion_rule_id** | **str** |  | [optional] 
**event_name** | **str** |  | [optional] 
**name** | **str** |  | 
**count_unit** | **str** |  | [optional] [default to 'events']
**value** | **str** |  | [optional] [default to 'none']
**value_per_conversion_micros** | **int** |  | [optional] 
**rule_fingerprint** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.mmm_conversion_goal import MmmConversionGoal

# TODO update the JSON string below
json = "{}"
# create an instance of MmmConversionGoal from a JSON string
mmm_conversion_goal_instance = MmmConversionGoal.from_json(json)
# print the JSON string representation of the object
print(MmmConversionGoal.to_json())

# convert the object into a dict
mmm_conversion_goal_dict = mmm_conversion_goal_instance.to_dict()
# create an instance of MmmConversionGoal from a dict
mmm_conversion_goal_from_dict = MmmConversionGoal.from_dict(mmm_conversion_goal_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


