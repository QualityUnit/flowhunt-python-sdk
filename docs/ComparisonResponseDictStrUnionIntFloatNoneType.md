# ComparisonResponseDictStrUnionIntFloatNoneType


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**Dict[str, CurrentValue]**](CurrentValue.md) |  | 
**previous** | [**Dict[str, CurrentValue]**](CurrentValue.md) |  | 
**changes** | **Dict[str, float]** |  | 
**status** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.comparison_response_dict_str_union_int_float_none_type import ComparisonResponseDictStrUnionIntFloatNoneType

# TODO update the JSON string below
json = "{}"
# create an instance of ComparisonResponseDictStrUnionIntFloatNoneType from a JSON string
comparison_response_dict_str_union_int_float_none_type_instance = ComparisonResponseDictStrUnionIntFloatNoneType.from_json(json)
# print the JSON string representation of the object
print(ComparisonResponseDictStrUnionIntFloatNoneType.to_json())

# convert the object into a dict
comparison_response_dict_str_union_int_float_none_type_dict = comparison_response_dict_str_union_int_float_none_type_instance.to_dict()
# create an instance of ComparisonResponseDictStrUnionIntFloatNoneType from a dict
comparison_response_dict_str_union_int_float_none_type_from_dict = ComparisonResponseDictStrUnionIntFloatNoneType.from_dict(comparison_response_dict_str_union_int_float_none_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


