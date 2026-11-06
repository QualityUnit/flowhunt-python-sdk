# AmICitedEshopCurrencyResponse

One currency, its recent published series, and the domain's own rate.  ``latest_rate`` and ``history`` are the ECB's orientation — units of this currency per euro. ``override_rate`` is the opposite direction, into the reporting currency, because that is the direction the importer applies it in. Rates leave as floats rather than micros: unlike money they are ratios a screen plots, and no cent is being counted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency_code** | **str** |  | 
**latest_rate** | **float** |  | 
**latest_rate_date** | **date** |  | 
**history** | [**List[AmICitedEshopCurrencyRatePointResponse]**](AmICitedEshopCurrencyRatePointResponse.md) |  | 
**override_rate** | **float** |  | 
**is_reporting_currency** | **bool** |  | 
**comparison_rate** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_currency_response import AmICitedEshopCurrencyResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCurrencyResponse from a JSON string
am_i_cited_eshop_currency_response_instance = AmICitedEshopCurrencyResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCurrencyResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_currency_response_dict = am_i_cited_eshop_currency_response_instance.to_dict()
# create an instance of AmICitedEshopCurrencyResponse from a dict
am_i_cited_eshop_currency_response_from_dict = AmICitedEshopCurrencyResponse.from_dict(am_i_cited_eshop_currency_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


