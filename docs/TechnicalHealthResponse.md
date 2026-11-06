# TechnicalHealthResponse

Wrapper carrying the (possibly absent) health snapshot.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**snapshot** | [**TechnicalHealthSchema**](TechnicalHealthSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.technical_health_response import TechnicalHealthResponse

# TODO update the JSON string below
json = "{}"
# create an instance of TechnicalHealthResponse from a JSON string
technical_health_response_instance = TechnicalHealthResponse.from_json(json)
# print the JSON string representation of the object
print(TechnicalHealthResponse.to_json())

# convert the object into a dict
technical_health_response_dict = technical_health_response_instance.to_dict()
# create an instance of TechnicalHealthResponse from a dict
technical_health_response_from_dict = TechnicalHealthResponse.from_dict(technical_health_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


