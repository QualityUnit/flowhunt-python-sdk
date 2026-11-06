# MetaScalingProfitDeltaResponse

Daily profit change at one stated measurement horizon.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**horizon** | **str** |  | 
**delta_micros** | **float** |  | 
**observation_days** | **int** |  | 
**mature_customer_count** | **int** |  | 
**unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.meta_scaling_profit_delta_response import MetaScalingProfitDeltaResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaScalingProfitDeltaResponse from a JSON string
meta_scaling_profit_delta_response_instance = MetaScalingProfitDeltaResponse.from_json(json)
# print the JSON string representation of the object
print(MetaScalingProfitDeltaResponse.to_json())

# convert the object into a dict
meta_scaling_profit_delta_response_dict = meta_scaling_profit_delta_response_instance.to_dict()
# create an instance of MetaScalingProfitDeltaResponse from a dict
meta_scaling_profit_delta_response_from_dict = MetaScalingProfitDeltaResponse.from_dict(meta_scaling_profit_delta_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


