# CruxHistoryResponse

Response for the live CrUX History API timeline of a domain's homepage/origin.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 
**coverage** | **str** |  | 
**target** | **str** |  | [optional] 
**collection_periods** | **List[Dict[str, object]]** |  | [optional] 
**series** | **Dict[str, List[float]]** |  | [optional] 

## Example

```python
from flowhunt.models.crux_history_response import CruxHistoryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CruxHistoryResponse from a JSON string
crux_history_response_instance = CruxHistoryResponse.from_json(json)
# print the JSON string representation of the object
print(CruxHistoryResponse.to_json())

# convert the object into a dict
crux_history_response_dict = crux_history_response_instance.to_dict()
# create an instance of CruxHistoryResponse from a dict
crux_history_response_from_dict = CruxHistoryResponse.from_dict(crux_history_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


