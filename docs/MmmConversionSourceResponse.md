# MmmConversionSourceResponse

A GA4 conversion rule a model can take as its goal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_id** | **str** |  | 
**name** | **str** |  | 
**value_mode** | **str** |  | 
**fixed_currency** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.mmm_conversion_source_response import MmmConversionSourceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmConversionSourceResponse from a JSON string
mmm_conversion_source_response_instance = MmmConversionSourceResponse.from_json(json)
# print the JSON string representation of the object
print(MmmConversionSourceResponse.to_json())

# convert the object into a dict
mmm_conversion_source_response_dict = mmm_conversion_source_response_instance.to_dict()
# create an instance of MmmConversionSourceResponse from a dict
mmm_conversion_source_response_from_dict = MmmConversionSourceResponse.from_dict(mmm_conversion_source_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


