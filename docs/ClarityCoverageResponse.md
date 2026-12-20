# ClarityCoverageResponse

How much of the window is stored, and how the last daily pull went.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**stored_days** | **int** |  | 
**window_days** | **int** |  | 
**first_stored_date** | **date** |  | 
**last_stored_date** | **date** |  | 
**sync_state** | **str** |  | 
**last_error** | **str** |  | 
**last_note** | **str** |  | 

## Example

```python
from flowhunt.models.clarity_coverage_response import ClarityCoverageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ClarityCoverageResponse from a JSON string
clarity_coverage_response_instance = ClarityCoverageResponse.from_json(json)
# print the JSON string representation of the object
print(ClarityCoverageResponse.to_json())

# convert the object into a dict
clarity_coverage_response_dict = clarity_coverage_response_instance.to_dict()
# create an instance of ClarityCoverageResponse from a dict
clarity_coverage_response_from_dict = ClarityCoverageResponse.from_dict(clarity_coverage_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


