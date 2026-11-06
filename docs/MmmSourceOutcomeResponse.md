# MmmSourceOutcomeResponse

Represent MmmSourceOutcomeResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** |  | 
**label** | **str** |  | 
**first_date** | **date** |  | [optional] 
**last_date** | **date** |  | [optional] 
**weeks** | **int** |  | [optional] 
**currency** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.mmm_source_outcome_response import MmmSourceOutcomeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmSourceOutcomeResponse from a JSON string
mmm_source_outcome_response_instance = MmmSourceOutcomeResponse.from_json(json)
# print the JSON string representation of the object
print(MmmSourceOutcomeResponse.to_json())

# convert the object into a dict
mmm_source_outcome_response_dict = mmm_source_outcome_response_instance.to_dict()
# create an instance of MmmSourceOutcomeResponse from a dict
mmm_source_outcome_response_from_dict = MmmSourceOutcomeResponse.from_dict(mmm_source_outcome_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


