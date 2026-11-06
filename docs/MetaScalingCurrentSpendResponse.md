# MetaScalingCurrentSpendResponse

Observed daily spend over the trailing window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**spend_per_day_micros** | **float** |  | 
**observation_days** | **int** |  | 
**unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.meta_scaling_current_spend_response import MetaScalingCurrentSpendResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaScalingCurrentSpendResponse from a JSON string
meta_scaling_current_spend_response_instance = MetaScalingCurrentSpendResponse.from_json(json)
# print the JSON string representation of the object
print(MetaScalingCurrentSpendResponse.to_json())

# convert the object into a dict
meta_scaling_current_spend_response_dict = meta_scaling_current_spend_response_instance.to_dict()
# create an instance of MetaScalingCurrentSpendResponse from a dict
meta_scaling_current_spend_response_from_dict = MetaScalingCurrentSpendResponse.from_dict(meta_scaling_current_spend_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


