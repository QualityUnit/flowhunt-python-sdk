# CurrencyValueResponse

Serialize one amount without losing its source currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency** | **str** |  | 
**micros** | **int** |  | 

## Example

```python
from flowhunt.models.currency_value_response import CurrencyValueResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CurrencyValueResponse from a JSON string
currency_value_response_instance = CurrencyValueResponse.from_json(json)
# print the JSON string representation of the object
print(CurrencyValueResponse.to_json())

# convert the object into a dict
currency_value_response_dict = currency_value_response_instance.to_dict()
# create an instance of CurrencyValueResponse from a dict
currency_value_response_from_dict = CurrencyValueResponse.from_dict(currency_value_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


