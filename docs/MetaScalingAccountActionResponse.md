# MetaScalingAccountActionResponse

Account-level action and the report panel that triggered it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **str** |  | 
**triggered_by** | **str** |  | 
**panel** | **str** |  | 
**unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.meta_scaling_account_action_response import MetaScalingAccountActionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaScalingAccountActionResponse from a JSON string
meta_scaling_account_action_response_instance = MetaScalingAccountActionResponse.from_json(json)
# print the JSON string representation of the object
print(MetaScalingAccountActionResponse.to_json())

# convert the object into a dict
meta_scaling_account_action_response_dict = meta_scaling_account_action_response_instance.to_dict()
# create an instance of MetaScalingAccountActionResponse from a dict
meta_scaling_account_action_response_from_dict = MetaScalingAccountActionResponse.from_dict(meta_scaling_account_action_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


