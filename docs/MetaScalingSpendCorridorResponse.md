# MetaScalingSpendCorridorResponse

Daily spend range backed by a representative profitable tier.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**low_micros** | **int** |  | 
**high_micros** | **int** |  | 
**observation_days** | **int** |  | 
**profit_lower_bound_micros** | **float** |  | 
**unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.meta_scaling_spend_corridor_response import MetaScalingSpendCorridorResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaScalingSpendCorridorResponse from a JSON string
meta_scaling_spend_corridor_response_instance = MetaScalingSpendCorridorResponse.from_json(json)
# print the JSON string representation of the object
print(MetaScalingSpendCorridorResponse.to_json())

# convert the object into a dict
meta_scaling_spend_corridor_response_dict = meta_scaling_spend_corridor_response_instance.to_dict()
# create an instance of MetaScalingSpendCorridorResponse from a dict
meta_scaling_spend_corridor_response_from_dict = MetaScalingSpendCorridorResponse.from_dict(meta_scaling_spend_corridor_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


