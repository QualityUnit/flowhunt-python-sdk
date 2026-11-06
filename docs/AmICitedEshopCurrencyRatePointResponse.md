# AmICitedEshopCurrencyRatePointResponse

One published rate on one business day.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rate_date** | **date** |  | 
**rate** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_currency_rate_point_response import AmICitedEshopCurrencyRatePointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCurrencyRatePointResponse from a JSON string
am_i_cited_eshop_currency_rate_point_response_instance = AmICitedEshopCurrencyRatePointResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCurrencyRatePointResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_currency_rate_point_response_dict = am_i_cited_eshop_currency_rate_point_response_instance.to_dict()
# create an instance of AmICitedEshopCurrencyRatePointResponse from a dict
am_i_cited_eshop_currency_rate_point_response_from_dict = AmICitedEshopCurrencyRatePointResponse.from_dict(am_i_cited_eshop_currency_rate_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


