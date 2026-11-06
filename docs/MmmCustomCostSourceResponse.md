# MmmCustomCostSourceResponse

Represent MmmCustomCostSourceResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**first_date** | **date** |  | 
**last_date** | **date** |  | 
**currency** | **str** |  | 
**channel_id** | **str** | Marketing channel the cost is assigned to; map the channel rather than the cost so it is not counted twice | [optional] 

## Example

```python
from flowhunt.models.mmm_custom_cost_source_response import MmmCustomCostSourceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmCustomCostSourceResponse from a JSON string
mmm_custom_cost_source_response_instance = MmmCustomCostSourceResponse.from_json(json)
# print the JSON string representation of the object
print(MmmCustomCostSourceResponse.to_json())

# convert the object into a dict
mmm_custom_cost_source_response_dict = mmm_custom_cost_source_response_instance.to_dict()
# create an instance of MmmCustomCostSourceResponse from a dict
mmm_custom_cost_source_response_from_dict = MmmCustomCostSourceResponse.from_dict(mmm_custom_cost_source_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


