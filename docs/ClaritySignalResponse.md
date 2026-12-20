# ClaritySignalResponse

One frustration or error signal across the site.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**signal** | **str** | rage_clicks, dead_clicks, quickbacks, error_clicks, excessive_scrolls or script_errors | 
**sessions** | **int** |  | 
**count** | **int** |  | 
**rate** | **float** |  | 
**previous_rate** | **float** |  | 

## Example

```python
from flowhunt.models.clarity_signal_response import ClaritySignalResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ClaritySignalResponse from a JSON string
clarity_signal_response_instance = ClaritySignalResponse.from_json(json)
# print the JSON string representation of the object
print(ClaritySignalResponse.to_json())

# convert the object into a dict
clarity_signal_response_dict = clarity_signal_response_instance.to_dict()
# create an instance of ClaritySignalResponse from a dict
clarity_signal_response_from_dict = ClaritySignalResponse.from_dict(clarity_signal_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


