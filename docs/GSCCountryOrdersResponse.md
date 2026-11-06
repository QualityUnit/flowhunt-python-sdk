# GSCCountryOrdersResponse

The shop's orders and net revenue into one country.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country** | **str** |  | 
**orders** | **int** |  | 
**revenue_micros** | **int** |  | 

## Example

```python
from flowhunt.models.gsc_country_orders_response import GSCCountryOrdersResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GSCCountryOrdersResponse from a JSON string
gsc_country_orders_response_instance = GSCCountryOrdersResponse.from_json(json)
# print the JSON string representation of the object
print(GSCCountryOrdersResponse.to_json())

# convert the object into a dict
gsc_country_orders_response_dict = gsc_country_orders_response_instance.to_dict()
# create an instance of GSCCountryOrdersResponse from a dict
gsc_country_orders_response_from_dict = GSCCountryOrdersResponse.from_dict(gsc_country_orders_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


